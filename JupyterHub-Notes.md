# JupyterHub on Kubernetes Notes

## References, Inspiration and Heavy Lifting


* [Jupyterhub](https://github.com/jupyterhub/jupyterhub) 
* [Zero to JupyterHub](https://zero-to-jupyterhub.readthedocs.io/en/latest/) project ([repo](https://github.com/jupyterhub/zero-to-jupyterhub-k8s))
* [KubeSpawner](https://github.com/jupyterhub/kubespawner) 

## Service Discovery


## KubeSpawner
[KubeSpawner](https://github.com/jupyterhub/kubespawner) is a [Jupyterhub](https://github.com/jupyterhub/jupyterhub) [Spawner](https://github.com/jupyterhub/jupyterhub/blob/master/jupyterhub/spawner.py) designed to spawn single-user-notebooks (SUNs) into a kubernetes cluster. It's used by the magnificent [Zero to JupyterHub](https://zero-to-jupyterhub.readthedocs.io/en/latest/) project ([repo](https://github.com/jupyterhub/zero-to-jupyterhub-k8s)).

KubeSpawner introduces it's own set of configuration parameters, which are documented [here](https://jupyterhub-kubespawner.readthedocs.io/en/stable/spawner.html#module-kubespawner.spawner).

Here is a minimal Jupyterhub configuration file that uses KubeSpawner. This is lifted almost directly from the (current time of writing) KubeSpawner repo and is used for development.

```Python
import os

c.JupyterHub.spawner_class = 'kubespawner.KubeSpawner'

c.JupyterHub.ip = '0.0.0.0'
c.JupyterHub.hub_ip = '0.0.0.0'

# Don't try to cleanup servers on exit - since in general for k8s, we want
# the hub to be able to restart without losing user containers
c.JupyterHub.cleanup_servers = False

# First pulls can be really slow, so let's give it a big timeout
c.KubeSpawner.start_timeout = 60 * 5

# Our simplest user image! Optimized to just... start, and be small!
c.KubeSpawner.singleuser_image_spec = 'jupyterhub/singleuser:0.8'

# The spawned containers need to be able to talk to the hub through the proxy!
c.KubeSpawner.hub_connect_ip = os.environ['HUB_CONNECT_IP']
c.JupyterHub.hub_connect_ip = os.environ['HUB_CONNECT_IP']

c.KubeSpawner.singleuser_service_account = 'default'

# Do not use any authentication at all - any username / password will work.
c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'
```
### Configuration
KubeSpawner is like other Jupyter project software and particularly like any addition to JupyterHub. KubeSpawner configures with [Traitlets](https://traitlets.readthedocs.io/en/latest/) as managed by JupyterHub: a python file is read in with a context that includes an ipyton `Config` object already instanced as the variable `c`. It means you can use arbitrary python (including import statements, though you should be sure that the module you want is available on the system. KubeSpawner defines configuration in the namespace `Kubespawner` so all configuration will take the form of `c.KubeSpawner.<variable> = <value>`. This configuration must find its way into the JupyterHub config file, usually called: `jupyterhub_config.py` as above.

### Service Account

### Basic Operation
In essence, all spawners are responsible for:

* Start the notebook process
* Poll wether the notebook is still running
* Stop the notebook.

It should be obvious that there are any number of additional responsibilities of the spawner when it comes to resource allocation, for some spawners these are taken care of by the underlying mechanism that the spawner is managing e.g. Localprocess spawner allows the underling OS to handle resource management like users, notebook storage, cpu, and memory allocation.

The `KubeSpawner`, relying on Kubernetes, gets much of this for free, but, in particular, notebook storage needs some configuration to work.

In some sense `KubeSpawner` is just a wrapping around the Python Kubernetes clientcmd apis. That's an oversimplification though. `KubeSpawner` is more accurately a kind of controller that keeps local state about kubernetes resources and then manages appropriate. To that end two important `KubeSpawner` abstractions are `KubeSpawner` itself, which is sub-classed from JupyterHub `Spawner` ([repo](https://github.com/jupyterhub/kubespawner/blob/master/kubespawner/spawner.py)) and `NamedResourceReflector` ([repo](https://github.com/jupyterhub/kubespawner/blob/master/kubespawner/reflector.py)). The spawner code defines a `PodReflector` subclassed from `NamespacedResourceReflector.

`NamespacedResourceReflector` is responsible for 'keeping a local up-to-date copy of a set of kubernetes resources'. It's designed as a singleton for each Kind of kubernetes resource. It works by calling a Kubernetes api to `list` the particular resource, within a namspace, for a specific version, and with a set of labels to select on. This is run once to set up local state (a dictionary of resources), then in a separate thread. There is time-out logic to shut down the thread if there is a failure in the listing calls.

#### Poll

`KubeSpawner` instances a single `PodReflector` to watch SUN pods it has created. This makes the implementation of `KubeSpawner.poll(self)` a dictionary lookup on the `PodRelfector`.

#### Start

The primary entrypoint for Spawner is: `Spawner.start(self)`. `KubeSpawner` does its just by creating a specification for a `Pod` and tries to create it. If it finds an existing pod of the same name it will try to `KubeSpawner.stop()` it. On success it returns the ip and port of the running Pod.

#### Stop

Exit is through `KubeSpawner.stop(self, now=false)`. Which performs a Kubernetes `delete_namepsaced_pod` call.
`stop` then waits for the pod to be deleted by polling on `PodReflector.Pods.get(self.pod_name)

### Configuring notebook storage
By default `KubeSpawner` uses the local storage that is attached to the container. Since this is ephemeral, disappearing with the container, it's not so useful as Notebook storage. In a kubernetes environment you want to attach this to a more permeanent `PersistentVolume` (pv). The currently recommended way to do this is through kubernetes `PersistentVolumeClaims` (pvc). On creating a pvc, Kubernetes will create an appropriatly sized and named pv. Further creations of pvcs with the same name and storage capacity will reference the kubernetes created pv. So the strategy is: 
* Create a PVC for each SUN
* Reference that PVC as a volume in SUN container spec
* Mount the volume in the SUN container spec

`KubeSpawner` will do all of the above.

#### Creating a PVC

The first thing that `KubeSpawner.start()` does is check configuration `config c.KubeSpawner.user_storage_pvc_ensure`. If that is `true` then `start()` executes a `create_namespaced_volume_claim` on the cluster. If that function suceeds we have a new pvc and associated storage, if it fails because the cluster already has the pvc, it silently continues, otherwise it reports an error.

There are a number of configurations that are relevant to the pvc creation

|Config|Type|Description|Default|Sample|
|--|--|--|--|--|
c.KubeSpawner.user_storage_pvc_ensure|Boolean|describes wether or not to check and create if missing a pvc|False|True|
c.KubeSpawner.pvc_name_template|Unicode|'claim-{username}{servername}'|'notebook-{username}'|
c.KubeSpawner.user_storage_capacity|Unicode|How much storage to ask for in the PVC|None|10Gi|
c.KubeSpawner.user_storage_class|Unicode|What kind of storage to use, often provider dependent|None||
c.KubeSpawner.user_storage_access_modes|List[Unicode]|Kubernetes storage access modes|None|ReadWriteOnce|

#### Pod manifest

There are a number of configurations related to the pod manifest, two that necessary for managing the user volume on the SUN.

|Config|Type|Description|Default|Sample|
|--|--|--|--|--|
c.KubeSpwaner.volumes|List(Unicode)|List of Kubernetes volume specifications for mounting to the users pod|None|`'name': 'home', 'persistentVolumeClaim': { 'claimName': 'notebook-{username}' }' `|
|c.KubeSpawner.volume_mounts|List(Unicode)|List of kubernetes volume mount specifications|None|`'name': 'home', 'mountPath': '/home/jovyan'`|

#### Example Config

Putting all of this together, below is the simple config including setting up the `KubeSpawner` support for creating SUN cluster persistent storage. 

```python
import os

c.JupyterHub.spawner_class = 'kubespawner.KubeSpawner'

c.JupyterHub.ip = '0.0.0.0'
c.JupyterHub.hub_ip = '0.0.0.0'

# Don't try to cleanup servers on exit - since in general for k8s, we want
# the hub to be able to restart without losing user containers
c.JupyterHub.cleanup_servers = False

# First pulls can be really slow, so let's give it a big timeout
c.KubeSpawner.start_timeout = 60 * 5

# Our simplest user image! Optimized to just... start, and be small!
c.KubeSpawner.singleuser_image_spec = 'jupyterhub/singleuser:0.8'

# The spawned containers need to be able to talk to the hub through the proxy!
c.KubeSpawner.hub_connect_ip = os.environ['HUB_CONNECT_IP']
c.JupyterHub.hub_connect_ip = os.environ['HUB_CONNECT_IP']

c.KubeSpawner.singleuser_service_account = 'default'

# Do not use any authentication at all - any username / password will work.
c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'

# Let's create a home directory via a PVC.
c.KubeSpawner.user_storage_pvc_ensure = True
# c.KubeSpawner.pvc_name_template  = 'notebook-{user}-{server}'
c.KubeSpawner.user_storage_capacity = '10Gi'
c.KubeSpawner.volumes = [{
        'name': 'home',
        'persistentVolumeClaim': {
            'claimName': 'notebook-{username}'
        }
}]
c.KubeSpawner.volume_mounts = [{
    'name': 'home',
    'mountPath': '/home/jovyan'
}]
```


### Development Environment
The KubeSpawner [`SETUP.md`](https://github.com/jupyterhub/kubespawner/blob/master/SETUP.md) describes a clever method for setting up Minkube to run a environment that will enable Jupyterhub with KubeSpawner to run on the local machine, but have it talk to a Kubernetes cluster for the purposes of spawning notebooks. Makes debugging and learning much much more efficient (otherwise you end up creating new Docker images and Helm upgrading or otherwise to restart the hub). 

This seems to have gotten much less complicate then when originally proposed and suggests that we might easily do this without VirtualBox.

Essentially

* Install minikube as a container environment on VirtualBox
* Create a route to minikube in local 127.17.0.0 (which I believe is the default internal kube network)
* Use the local network that VirtualBox creates to allow the pods to contact to the hub in local space.
* Clone the KubeSpawner workspace locally
* setup a virtualenv for development
* install dummyauthenticator (forgoes proper auth - allows anyone to login)
* install dependencies
* install the configurable HTTP proxy
* Set up an environment variable HUB_CONNECT_IP to pass to the notebooks
* fire up Jupyterhub --no-ssl --debug

#### Route the internal kubenetwork addresses used locally to minikube

1. Start Minikube
2. Add a route to allowing us to talk to pods
```sh
sudo route -n add -net 127.17.0.0/60 $(minikube.ip)
```

#### Set up HUB_CONNECT_IP so notebooks on minikube can talk back to the hub.

The HUB_CONNECT_IP environment is used in the configfile to set up the hub ip address.
```sh
export HUB_CONNECT_IP=`ifconfig vboxnet0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'`
```

## Launching the notebook server

What the Spawner does is create a process that runs a [Jupyter Notebook](https://github.com/jupyter/notebook) server. To enable this JupyterHub creates a class `SinglueUserNotebookApp(NotebookApp)` found [here](https://github.com/jupyterhub/jupyterhub/blob/master/jupyterhub/singleuser.py) subclassing the Jupyter Notebook `NotebookApp` found [here](https://github.com/jupyter/notebook/blob/master/notebook/notebookapp.py).

`SingleUserNotebookApp` then, gets run as a command line in the process created by the Spawner.

Practically what this means is that an image that is going to act as a notebook server, configured with whatever libraries you want, not only has to have the `Notebook` package installed, it needs `JupyterHub` too. Then the container is simply instructed to run `jupyterhub-singleuser`. By default there are a large number of environment variables that are expected to make singleuser work. In particular `JUPYTERHUB_API_TOKEN` needs to be set. The Spawner should take care of all of this.










