# JupyterHub Notes
## KubeSpawner
[KubeSpawner](https://github.com/jupyterhub/kubespawner) is a [Jupyterhub](https://github.com/jupyterhub/jupyterhub) [Spawner](https://github.com/jupyterhub/jupyterhub/blob/master/jupyterhub/spawner.py) designed to spawn single-user-notebooks (SUNs) into a kubernetes cluster. It's used by the magnificent [Zero to JupyterHub](https://zero-to-jupyterhub.readthedocs.io/en/latest/) project ([repo](https://github.com/jupyterhub/zero-to-jupyterhub-k8s)).

KubeSpawner introduces it's own set of configuration parameters, which are documented [here](https://jupyterhub-kubespawner.readthedocs.io/en/stable/spawner.html#module-kubespawner.spawner).

Here is a minimal Jupyterhub configuration file that uses KubeSpawner. This is lifted almost directly from the (current time of writing) KubeSpawner repo and is used for development.

```Python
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
Kubespawner can be configured to mount volumes. To do so you'll want 