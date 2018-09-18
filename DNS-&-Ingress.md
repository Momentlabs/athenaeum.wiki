# DNS & Ingress

To enable public access to the system, access to the JupyterHub proxy service, not the API, must be provided through a publicly accessible URL. Say `notebooks.athenaeumnb.com` (in practice, this might be a fleet of addresses notebook-X.athenaeumnb.com or customer.notebooks.athenaeumnb.com). Of course, this access needs to be TLS terminated.

The solution involves managing DNS, getting and configuring IP addresses and Kubernetes machinery for exposing services outside the cluster.

The Kubernetes `Ingress` object is a place to start, though there are many caveats some of which have not been well explored yet. However, to leverage Certificate Management software that automates TLS certs, `Ingress` will naturally play a part. `Ingress` configuration is also reasonably straight forward. That said, there are performance issues with certain and possibly all current `Ingress` solutions that have to be managed.

Here are some current assumptions

* TLS cert/key paris are stored as Kubernetes `Secret` resources. 
* CertManager will be used to support this.


### Notes on Z2JH

The Zero-to-JupyterHub implementation has a lot of bells and whistles configuration enabling all kinds of choices, in particular you can set `.Values.proxy.https.type = letsencrypt` which causes KubeLego, Let's Encrypt and Ingress-Nginx to support TLS Certificate Management (there is more configuration here to get it right).

* **proxy-public** A service
  * Type: `LoadBalancer` exposing port 80/443 (if you support HTTPS) 
  * Selects on component `proxy` unless you've set `letsencrypt` (as above) in which case you select on component `autohttps`. 
  * for Port 80 targets port 8000 unless you've set `letsencrypt` in which case targets port 80.
  * for Port 443 targets port 443, unless there are some manual HTTPs cert setups.
* **autohttps** A deployment
  * Runs containers `KubeLego` and `nginx-ingress-controller`. 
  * nginx-ingress-controller
    * Listens on  Port 80 and 443 as expected
    * Runs liveness and readiness probes on /healthz at port 10254
    * Seems to set itself up as an with an Ingress class name of jupyterhub-proxy-tls.
  * kube-lego
    * Listens on port 8080
    * Runs liveness and readiness probes on /healthz at port 8080
* **jupyterhub-internal** Ingress
  * points at `path: /` and backed `service: proxy-http` and `serviceName: 8000`
  * With annotation:
    * `kubernetes.io/ingress.provider: nginx`
    * `kubernetes.io/ingress.class: jupyterhub-proxy-tls`
    * `hub.jupyter.org/tls-terminator: "true"`
    * Sets the hosts name via Value to something like: notebooks-1.athenaeumnb.com
* **proxy-http** A Service
  * type: `ClusterIP`
  * selects on `proxy`
  * exposes port 8000 on target of 8000
* **proxy** A Deployment
  * Runs a single container named 'chp' which is the Configurable HTTP Proxy.
  * There are configuration variables to set SSL key/cert but are not used in the letsencrypt case (though I expect they could be.


* Other thing.


