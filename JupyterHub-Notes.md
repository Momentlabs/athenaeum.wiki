# JupyterHub on Kubernetes Notes

## References, Inspiration and Heavy Lifting

* [Jupyterhub](https://github.com/jupyterhub/jupyterhub) 
* [Zero to JupyterHub](https://zero-to-jupyterhub.readthedocs.io/en/latest/) project ([repo](https://github.com/jupyterhub/zero-to-jupyterhub-k8s))
* [KubeSpawner](https://github.com/jupyterhub/kubespawner) 

## Configuration

> THIS ALL NEEDS TO BE EDITED. ITS GOT MOST OF THE INFROMATION BUT IT NEEDS RESTRUCTURING TO MAKE MORE CLEAR
> AND CLEANING TO GET IT RIGHT

### Dynamic Configuration, Helm and ConfigMaps

#### values.yaml

```yaml
hub:
...
  service:      
    # This is left blank for the default case (get the name from the file system and Release)
    # Otherwise use it and it will set eveything else needed downstream.
    name:
```

#### templates/_helpers.tpl

```


```

#### templates/hub/service.yml

```yaml

...
metadata:
  name: {{ template 'athenaeum.fullname' . }}

spec:
  type: {{ .Values.hub.service.type }}
  ports: 
    - port: 8081
      targetPort: 8081
      protocol: TCP
```


#### images/athenaeum_hub/jupyterhub_config.py

```python
...
(host_env, port_env) = pod_services_vars(config.hub.serviec_name)
...
```


#### Service Configuration

This is about telling JupyterHub and KubeSpawner what URL to use to get access to the Hub _internally_. 
Service Discovery is through Kubernetes service environment variables. Given that `KubeSpawner` is a Kubernetes aware application it might make more sense for the Kubernetes to either use dns or and endpoint, but that is for something later. While `KubeSpawner` has configuration for `hub_connect_host` and `hub_connect_port`, it doesn't have a `hub_connect_url`. It appears that JupyterHub passes down `hub_connect`  configuration to `KubeSpawner` so it's only necessary to set the `JupyterHub` variables.

1. Delivering the environment variables names, derived from the service name to `jupyterhub_config.py` through to JupyterHub itself. 
2. Creating a service name from the various deploy/update time variables used by Helm.

In the first case, we create a `ConfigMap` that drops a yaml file into /etc/athenaeum/config.yaml. This is read in  by `jupyterhub_config.py` and converted to a python dictionary which is then referenced by the rest of the `jupyterhhub_config.py` file at JupyterHub start up.

##### templates/hub/configmap.yaml

Here, the yaml configuration is supplied as a string that is put into the single config variable. This allows it to be stored as a file as opposed to individual configuration variables.

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: hub-configmap
  labels:
    app: athenaeum
data:
  config: |-
    hub:
      service_name: {{ .Values.hub.service.name }}
      uid: {{ .Values.hub.uid }}
      gsGid: {{ .Values.hub.fsGid }}
```

##### templates/hub/deployment.yaml

In the deployment define the volume from the `ConfigMap` specifying the single key, `config`, and mapping it to a path value that will be mounted, `config.yaml`, and then mounting that volume at `/etc/athenaeum`.

```yaml
apiVersion: apps/v1beta2
kind: Deployment
metadata:
  name: {{ include "athenaeum.fullname" . }}
  labels:
    {{- include "athenaeum.labels" . | nindent 4}}
  spec:
    template:
      spec:
        volumes:
          - name: hub-config
            configMap:
              name: hub-configmap
              items:
              - key: config
                path: config.yaml
        containers:
          volumeMounts:
          - mountPath: /etc/athenaeum/
            name: hub-config
```

##### Jupyterhub Config

Then finally, in `jupyterhub_config.py` the `ConfigMap` generated yaml file is read in from `/etc/athenaeum/config.yaml` which is converted to a python object and then the service name is referenced from that object as `config.hub.service_name`.

> In the end, in order to get the attribute syntax we want `config.hub.service_name` we have to take the `dictionary` or `list` returned by `yaml.safe_load(stream)` and create an object with the appropriate attributes. We also take the opportunity to add an attribute syntax to lists `list.l0` for `list[0]`.

This also suggets a more general concern. By configuring the `ConfigMap` with a single configuration variable and as string of yaml, you have to manage the potentially missing configuraiton in the yaml file. If each value was mapped to a single configuration variable in the `ConfigMap` the file system would tell you if the value was there or not when you were reading it in. The Z2H implementation makes use of this with functions that provide a default value if the file with the variable in it isn't there. Clearly you can build similar logic around the dict, and python has the `key in dict` syntax for dealing with this. The real point is that missing configuration values should be considered and dealt with somehow. Which, in many cases works fine as you probably want a panic if the configuration is bad.

Below is a sketch, there is more error checking and definition involved in the real thing.

```python
import os
import yaml

# ... Define the ObjectDictionary and associated ObjectList.

config_path = '/etc/athenaeum/config.yaml'
with open(config_path) as f:
  config = ObjectDictionary(yaml.safe_load(f))

def pod_service_vars(service_name):
  n = name.upper()
  return ("{}_SERVICE_HOST".format(n), "{}_SERVICE_PORT".format(n))

def get_env(env_key):
  return os.environ[key] if key in os.environ else None

(host_env, port_env) = pod_service_vars(config.hub.service_name)
hub_service_host = get_env(host_env)
hub_service_port = get_env(port_env)
hub_service_url = "http://{}:{}".format(hub_service_host, hub_service_port)
if hub_service_host and hub_service_port:
  c.JupyterHub.hub_connect_url = hub_service_url
```

For the second case, the service will be composed of the name of the service (e.g. hub or proxy) and the Helm `.Release`. Note there needs to be additional configuration to handle the situation where you want JupyterHub to fire up the proxy processes itself, as opposed to a separate proxy `Deployment`.


## Service Discovery

There are a number of processes that make up a JupyterHub installation. At least there are the Hub, the Proxy, and the Single User Notebook (SUN). The ip and port addresses these services run at depend on how the installation is configured. In order to function, the Proxy and the SUN need to know the IP and Port of the Hub, the Hub needs to know the IP and Port of the Proxy, and the Hub and Proxy need to know where each SUN is. 

Since the Hub is responsible for spinning up the SUN through the Spawner and the Hub informs the Proxy how to route to a SUN, SUN discovery is managed internally by JupyterHub. 

The Proxy and Hub however are managed by configuration which is set statically at Hub startup (and Proxy startup, if managed separately from the Hub). This implies that if Hub or Proxy addresses change then either the Hub restarts or the system ensures that the configuration parameters are set such that they survive the change (e.g. DNS lookup). 

The relevant configuration variables are below, note they've undergone some changes over releases. 

|Config                                |Default  |Description |
|--|--|--|
c.JupyterHub.bind_url                  | Unicode(http://:8000) |The address the Proxy _binds_ to |
c.JupyterHub.ip                        | Unicode('') | Public facing ip the Proxy _binds_ to |
c.JupyterHub.port                      | Int(8000)   | Public facing port the Proxy _binds_ to |
c.JupyterHub.hub_bind_url              | Unicode('') |The internal URL where the Hub _binds_ to |
c.JupyterHub.hub_ip                    | Unicode('127.0.0.1')| The ip address the Hub  _binds_ to |
c.JupyterHub.hub_port                  | Int(8081) | The port the Hub _binds_ to|
c.JupyterHub.hub_connect_url           | Unicode('') | The URL for Proxy/Spawner/SUN/Services to connect to the hub |
c.JupyterHub.hub_connect_ip            | Unicode('') |The internal IP for Proxy/Spawner/SUN/Services to connect to the hub |
c.ConfigureableHTTPProxy.api_url       | Unicode('127.0.0.1:8001') | The ip (or hostname of the proxy's API endpoint |

These are _deprecated_ configuration parameters.

|Config                                           |Default       |Use Instead |
|--|--|--|
c.JupyterHub.hub_connect_port                     | Int(0)       | c.JupyterHub.hub_connect_url |
c.JupyterHub.proxy_api_ip                         | Unicode ('') | c.ConfigurableHTTPProxy.api_url |
c.JupyterHub.proxy_api_port                       | Int(0)       | c/ConfigurableHTTPProxy.api_url |

A couple of things should become apparent here. 

1. There is a move to provide general URL's rather than IP port pairs.
2. There is an important distinction between the address that the service (Proxy, Hub, SUN) binds and where others should go looking for it. 

This last point provides an indirection that's used for Service Discovery. I expect the first point hints at this as well. 

### Kubernetes Service

There are three popular ways to do Service Discovery in Kubernetes. Two involve using the [Service resource](https://kubernetes.io/docs/concepts/services-networking/service/).
The third, which requires that the application be Kubernetes aware involves Kubernetes `Endpoints` - actually `Endpoints` are down there anyway, `Service` is an abstraction that uses them.

The `Service` resource is essentially an object that exposes an IP address, selects Pods using a selector in the usual way and maps ports from a Pod to the exposed IP address. Of course you can determine a mapping between the PODs port and a different arbitrary port on the Service. There are a number of interesting other things you can do with Services (use names instead of port numbers, attach `Endpoints` to a Service rather than use a Pod Selector). But for the JupyterHub case the above is about right.

The default way `Service` works (and the way we will use it here) is to map an _internal_ ip address for the cluster - the `ClusterIP` - and route traffic to the pods that have been selected by the service. The routing choices depend on the implementation and configuration, but if there is only one pod selected that's where the traffic goes.

From a service discovery perspective the value is that the service can be reached from the relatively durable and stable IP/Port address provided by the `Service` as the Pods come and go. The application only needs to discovery the `Service` address at startup. 

### Environment Variable Service Discovery

To facilitate Service Discovery Kubernetes politely adds a set of environment variables for each active `Service` to a `Pod` when it is started. The two variables we'll concern ourselves with here are (Kubernetes supports the Docker container links variables as well):

```
{ServiceName}_SERVICE_HOST
{ServiceName}_SERVICE_PORT
```
Providing the the IP address and the Port respectively from the `Service` resource.

This is what the Zero To JupyterHub project uses.

Services for the relevant Hub and Proxy points are created and the Environment variables are read at startup time directly in the configuration file.

```Python
import os
c.JupyterHub.hub_connect_ip = os.environ["HUB_SERVICE_HOST"]
c.JupyterHub.hub_connect_port = os.environ["HUB_SERVICE_PORT"]
```

and similarly for the Proxy.

> _This only works if the Service is created before the Pod._

So long as the `Service` object is created before any `Pod` that needs it, the `Pod` will have the appropriate environment variables available for use. Of course, if the `Service` hasn't been created, then there are no environment variables to insert.

In the Zero to JupyterHub case this is not an issue. It's not clear if Helm manages this explicitly or if the timing associated with the deploy is such that it just works, but it does work.

### Cluster DNS

An optional Kubernetes add on is a cluster DNS server. The DNS server watches for new `Services` and creates DNS records for each. This allows Pods to do name resolution and so Service Discovery through DNS.

Records are created as referenced by their namespace. So, in the `"jupyterhub-production"` name space the `hub` service would appear as: `hub.jupyterhub-production`.

In addition there is support for DNS SRV (service) records for named ports. This if you named your ports in the `Pods` and `Service` resources, you can refer to them in the DNS lookup. In this case, presuming a port name of `http` with protocol `TCP` a query for `"_http._tcp.hub.jupyterhub-production" should resolve to the right port number. 

It remains to be tested by it would seem reasonable that this could be leveraged in Jupyterhub.

> There is no ordering issue here. The DNS name is durable and once the service is available 
> will resolve as needed.

### Notes and Caveats

#### Basic Configuration

Putting all of the above together we have for the networking and service discovery configuration something like this:

```Python
import os

# Bind to all interfaces.
c.JupyterHub.hub_ip = "0.0.0.0"
# c.JupyterHub.hub_port defaults to 8000

c.JupyterHub.hub_connect_ip = os.environ["HUB_SERVICE_HOST"]
c.JupyterHub.hub_connect_port = os.environ["HUB_SERVICE_PORT"]
c.KubeSpawner.hub_connect_ip = os.environ["HUB_SERVICE_HOST"]
c.KubeSpawner.hub_connect_port = os.environ["HUB_SERVICE_PORT"]
```

Which should probably be changed to:

```Python
import os
c.JupyterHub.hub_bind_url="0.0.0.0:8000"

hub_connect_url = "{}:{}".format(os.environ["HUB_SERVICE_HOST"],os.environ["HUB_SERVICE_PORT"]
c.JupyterHub.hub_connect_url = hub_connect_url
c.KubeSpawner.hub_connect_url = hub_connect_url
```

TODO: ADD THE Proxy.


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

|Config                                |Type          |Description                                         |Default|Sample|
|--|--|--|--|--|
c.KubeSpawner.user_storage_pvc_ensure  |Boolean       |Wether or not to check a pvc if one's not there      |False |True|
c.KubeSpawner.pvc_name_template        |Unicode       |What to call the pvc (template with substituion      |'claim-{username}{servername}'|'notebook-{username}'|
c.KubeSpawner.user_storage_capacity    |Unicode       |How much storage to ask for in the PVC               |None|10Gi|
c.KubeSpawner.user_storage_class       |Unicode       |What kind of storage to use, often provider dependent|None||
c.KubeSpawner.user_storage_access_modes|List[Unicode] |Kubernetes storage access modes                      |None | ReadWriteOnce |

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

## Launching the Notebook Server

What the Spawner does is create a process that runs a [Jupyter Notebook](https://github.com/jupyter/notebook) server. To enable this JupyterHub creates a class `SinglueUserNotebookApp(NotebookApp)` found [here](https://github.com/jupyterhub/jupyterhub/blob/master/jupyterhub/singleuser.py) subclassing the Jupyter Notebook `NotebookApp` found [here](https://github.com/jupyter/notebook/blob/master/notebook/notebookapp.py).

`SingleUserNotebookApp` then, gets run as a command line in the process created by the Spawner.

Practically what this means is that an image that is going to act as a notebook server, configured with whatever libraries you want, not only has to have the `Notebook` package installed, it needs `JupyterHub` too. Then the container is simply instructed to run `jupyterhub-singleuser`. By default there are a large number of environment variables that are expected to make singleuser work. In particular `JUPYTERHUB_API_TOKEN` needs to be set. The Spawner should take care of all of this.










