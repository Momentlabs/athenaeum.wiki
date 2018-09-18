# DNS, TLS & Ingress

To enable public access to the system, access to the JupyterHub proxy service, not the API, must be provided through a publicly accessible URL. Say `notebooks.athenaeumnb.com` (in practice, this might be a fleet of addresses notebook-X.athenaeumnb.com or customer.notebooks.athenaeumnb.com). Of course, this access needs to be TLS terminated.

The solution involves managing DNS, getting and configuring IP addresses and Kubernetes machinery for exposing services outside the cluster.

The Kubernetes `Ingress` object is a place to start, though there are many caveats some of which have not been well explored yet. However, to leverage Certificate Management software that automates TLS certs, `Ingress` will naturally play a part. `Ingress` configuration is also reasonably straight forward. That said, there are performance issues with certain and possibly all current `Ingress` solutions that have to be managed.

Here are some current assumptions

* TLS cert/key paris are stored as Kubernetes `Secret` resources. 
* CertManager will be used to support this.


### Notes on Z2JH

The Zero-to-JupyterHub implementation has a lot of bells and whistles configuration enabling all kinds of choices, in particular you can set `.Values.proxy.https.type = letsencrypt` which causes KubeLego, Let's Encrypt and Ingress-Nginx to support TLS Certificate Management (there is more configuration here to get it right).

* **proxy-public** A service `proxy/service.yaml`
  * This is the front end that the public sees.
  * Type: `LoadBalancer` exposing port 80/443 (if you support HTTPS) 
  * Selects on component `proxy` unless you've set `letsencrypt` (as above) in which case you select on component `autohttps`. 
  * for Port 80 targets port 8000 unless you've set `letsencrypt` in which case targets port 80.
  * for Port 443 targets port 443, unless there are some manual HTTPs cert setups.
* **autohttps** A deployment  `proxy/autohttps/deployment.yaml`
  * Runs containers `KubeLego` and `nginx`. 
  * nginx
    * container: quay.io/kubernetes-ingress-controller/nginx-ingress-controller
    * Listens on  Port 80 and 443 as expected
    * Runs liveness and readiness probes on /healthz at port 10254
    * Seems to set itself up as an with an Ingress class name of jupyterhub-proxy-tls.
    * proxy-http is the default backend that the Controller uses.
  * kube-lego
    * Listens on port 8080
    * Runs liveness and readiness probes on /healthz at port 8080
* **jupyterhub-internal** Ingress `proxy/autohttps/ingress-internal.yaml`
  * points at `path: /` and backed `service: proxy-http` and `serviceName: 8000`
  * With annotation:
    * `kubernetes.io/ingress.provider: nginx`
    * `kubernetes.io/ingress.class: jupyterhub-proxy-tls`
    * `hub.jupyter.org/tls-terminator: "true"`
    * Sets the hosts name via Value to something like: notebooks-1.athenaeumnb.com
* **proxy-http** A Service `proxy/autohttps/service.yaml`
  * type: `ClusterIP`
  * selects on `proxy`
  * exposes port 8000 on target of 8000
* **proxy** A Deployment `proxy/deployment.yaml`
  * Runs a single container named 'chp' which is the Configurable HTTP Proxy.
  * Exposes 8000 as proxy-public and 8001 as api named ports.
  * There are configuration variables to set SSL key/cert but are not used in the letsencrypt case?
  * It looks like it tries to put the chp on the same node as the hub (which makes some sense).


So, in the LetsEncrypt case it looks like

* `proxy-public` A publicly facing LoadBalancer `Service` is set up pointing to the deployment `autohttps:80/443`. The LoadBalancer service on GKE sets up a Google CLoud L4 load balancer (nginx?)
* `authttps` The load balancer routed to an Nginx container and load balancer (the ingress-controller) which looks to be TLS terminated by key/certs that KubeLego provides/got from Let's Ecnrypt and is listening on 80/443.
* `jupyterhub-internal` The internal ingress configures the Nginx load balancer to forward to the service `proxy-http:8000`
* `proxy-http` is a ClusterIP to the `proxy` deployment at port 8000.
* `proxy:8000` receives and distributes http traffic (https was already handled upstream) for JupyterHub and the single user notebooks, configured via its API on proxy:8001.

In the manual HTTPS case

* `proxy-public` the public LoadBalancer `Service`, routes incoming 80/443 directly to the deployment `proxy:8000/8443` directly.
* `proxy`'s chp container listens 8000/8443/8001 for http/https/api traffic and is configured to mount a key/certs via a Secret at `/etc/chp/tls/{tls.{key,crt}`.

Replicating most of the above with CerManger should be pretty straight forward

* Create a Certificate with CertManager that putting key/cert in a secret.
  * Specify the `Secret` name.

```yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
    name: notebooks.staging.athenaeumnb.com
    namespace: default
spec: 
    secretName: staging-athenaeumnb-com-tls
    issuerRef:
        name: letsencrypt-production
        kind: Issuer
    commonName: notebooks.staging.athenaeumnb.com
    dnsNames:
    - notebooks.staging.athenaeumnb.com
    acme:
        config:
        - http01:
            ingressClass: nginx
          domains:
          - notebooks.staging.athenaeumnb.com
```

* Create a `Service` <name-release>-proxy
  * Type: ClusterIP
  * port: 80
  * targetPort: 8000
  * select: <proxy-service-name> + usual default labels.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "athenaeum.proxy.service.name" . }}
  labels:
    {{- include "athenaeum.labels" . | nindent 4 }}
spec:
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 8000
      protocol: TCP
  selector:
    {{- include "athenaeum.service.selector" . | nindent 4 }}
```
* Create an `Ingress`
  * serviceName: <name-release>-proxy
  * servicePort: 80
  * port:http
  * path: /
  * annotations:  kubernetes.io/ingress.class: nginx

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata: 
  name: {{ "%s-ingress" (include "athenaeum.proxy.service.name" .)) }}
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  tls:
    - secretName: staging-athenaeumnb-com-tls
  rules:  
    - host: notebooks.staging.athenaeumnb.com
      http:
        paths:
        - path: "/"
          backend:
            serviceName: {{ include "athenaeum.proxy.servivce.name" . }}
            servicePort: 80
```


It seems that using CertManager you should be able to implement the manual case above, and move all Cert handling to CertManager manager with CertManager creating the secret that you can use as in the manual case and make the whole damn thing more efficient, and likely more performant. Removing one level of nginx has got to be a good idea.

Of course the root of all evil is preventative optimization before data has been collected.








