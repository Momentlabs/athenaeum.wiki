
![Cert Manager Diagram](https://cert-manager.readthedocs.io/en/latest/_images/high-level-overview.png)

# References and Other Resources

* [Cert manager documentation](https://cert-manager.readthedocs.io/en/latest/index.html)
* There is a [tutorial](https://github.com/ahmetb/gke-letsencrypt) for using Let's Encrypt on GKE that uses cert-manager.
* For an interesting and somewhat relevant discussion on the various modes of access to services on Kubernetes see this [article](https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0)


# Installation
Helm is the recommended way to deploy cert-manager. They publish a stable version of the chart. The full configuration guide is provided [here](https://github.com/helm/charts/blob/master/stable/cert-manager/README.md).

# Some Overview

It appears that cert-manager is an emerging standard Kubernetes service for, well, managing certs. 

## Certificates

Cert-manager describes a `Certificate`. This is a Kubernetes resource that defines a desired X.509 certificate. `Certificate` is a namespaced resource that references a cert-manager `Issuer` or `ClusterIssuer` for information about how to obtain the certificate. For an example see this part of the [documentation](https://cert-manager.readthedocs.io/en/latest/reference/certificates.html). If the `Certificate` references an `Issuer` both must reside in the same namespace. The `Certificate` may instead reference a `ClusterIssuer` which is non-namespaced.

The `Certificate` also contains other information for managing certs. Such as: the domain(s) where the cert will be used; where to store the resulting key and certificate; the name of the secret to store the key and certificate.

The spec for a certificate may reference an [ACME](https://en.wikipedia.org/wiki/Automated_Certificate_Management_Environment) Issuer, which is the protocol that Let's Encrypt uses for handling cert management.

## Issuers

`Issuers` and `ClusterIssuers` represent a certificate authority that can provide a signed x509 certificate (e.g. Let's Encrypt). You need one of these to get certificates for the cluster.

* An `Issuer` is scoped to a single namespace. Useful in a multi-tenant cluster where multiple independent parties are operating.
* A `ClusterIssuer` is scoped to the entire cluster. Useful to expose a cluster-wide mechanism for getting TLS certs from say, Let's Encrypt. You can create certs for different environments (e.g. production and staging).

## Ingress Controllers

It appears that the default ingress controller on GKE is problematic

* [Ingress on GKE creates HTTP Loadnalavnmer, but instances are marked as unhealthy](https://github.com/kubernetes/kubernetes/issues/20555)
* [Slow response times using default Ingress on GKE](https://groups.google.com/forum/#!topic/kubernetes-users/omg-b8_FcBM)
* [Long time-to-first-byte](https://github.com/kubernetes/ingress-gce/issues/245)

Google doesn't seem to want to deal with this or something _and_ this is the [recommended](https://cloud.google.com/kubernetes-engine/docs/tutorials/http-balancer) way to do HTTP(S) load balancing on GKE.

Instructions for this controller are found [here](https://github.com/kubernetes/kubernetes/tree/master/cluster/addons/cluster-loadbalancing/glbc#prerequisites)

The alternative and what I believe the Z2JH guys do is deploy the [ingress-nginx controller](https://github.com/kubernetes/ingress-nginx). There is a tutorial on this [here](https://cloud.google.com/community/tutorials/nginx-ingress-gke).

# INGRESS-NGINX

The current GKE ingress controller seems to have some serious performance issues. So we're going to use the Ingress-Nginx controller instead. This seems to be the general way to handle things.

Here are some resources for looking at this

* [GCE Tutorial: Nginx-Ingress-GKE](https://cloud.google.com/community/tutorials/nginx-ingress-gke)

This Diagram describes the basic architecture involved in using Ingress-Nginx on GKE.
![Ingress-Nginx on GKE block diagram](https://storage.googleapis.com/gcp-community/tutorials/nginx-ingress-gke/Nginx%20Ingress%20on%20GCP%20-%20Fig%2002.png)

So, GKE will front a Ingress-Nginx controller with it's own GC LoadBalancer. This is instantiated with a Kubernetes `Service` of type `LoadBalancer` in the usual way.

There is a simple Helm command to deploy this:
```shell
helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true
```

This helm chart sets up an RBAC for the controller presumably restricting it to the bare minimum of what it needs. It also sets up a a default back end, which returns a 404 on / and 200 on /healthz

From the tutorial

> An Ingress Resource is a collection of L7 rules for routing inbound traffic to Kubernetes services. The Ingress resource also determines which controller to use to serve traffic.

This last part is important and is handled by  kubernetes resource annotations on the Ingress resource. In particular to specify the Ingress-Nginx controller

```
annotations: kubernetes.io/ingress.class: nginx
```

It's worth noting that if this is not specified, on GKE, the default resource is used which can be forced with

```
annotations: kubernetes.io/ingress.class: gce
```

An example ingress manifest to use this (without https termination):

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: ingress-resource
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  rules:
  - http:
      paths:
      - path: /hello
        backend:
          serviceName: hello-app
          servicePort: 8080
```

## HTTPS Configuration

### Using CertManager.

CertManager ([docs](https://cert-manager.readthedocs.io/en/latest/index.html), [GitHub](https://github.com/jetstack/cert-manager/blob/release-0.5/docs/index.rst)) is the replacement for KubeLego. It's a general purpose solution for managing certificates and acts as a Kubernetes controller. It appears that CerManager will become a standard Kubernetes service. It has roots in projects that include KubeLego which was the solution for lets-encrypt that Z2JH used.

To make this work we do the following things

1. Install CertManager with Helm (we can revisit latter if we want to do this ourselves).
```bash
$ helm install \
    --name cert-manager \
    --namespace kube-system \
    stable/cert-manager
```
2. Create an Issuer that points to Let's Encrypt's server and provide it with our account email address. 
   1. In practice we create two Issuers
      1. A staging `Issuer` that allows us to bang on Let's Encrypt until we get it right, this points to the [staging](v) [API v2 endpoint](https://letsencrypt.org/docs/acme-protocol-updates/). This will generate certs that are issued by a Root Certificate that is **not present** in browser/client trust stores. So when you use this the browser will fail to validate it.
      2. A production `Issuer` that will point at the Let's Encrypt production API v2 endpoint which will issue valid certs. 
   2. We are currently setting up a configuration that uses HTTP challenges rather than DNS challenges.
3. Create a Certificate. The `Certificate` resource provides details on naming the secret where the key/cert files will be stored, Kubernetes namespace for the cert, which issuer to use, dnsNames and alt domains for the cert, and details for the challenge mechanism.

#### Automatic Certificate Creation

It [appears](https://cert-manager.readthedocs.io/en/latest/reference/ingress-shim.html) that we can set CertManager to automatically create certs for an `Ingress` if that ingress is properly annoated. This requires configuration to the CertManagers `ingress-shim` instructing it which `Issuer` to use.

TBD: Get this working.

#### Challenges

CertManager handles the domain ownership challenge that Let's Encrypt (and presumably other ACME providers) uses to ensure that you are the owner of a particular domain. There are currently two ACME defined methods CertManager supports for handling challenges

1. **DNS-01** You prove ownership of a domain by manipulating the DNS records of the domain in question.. This requires a `provider` is defined and [available] (https://cert-manager.readthedocs.io/en/latest/reference/issuers/acme/dns01.html#supported-dns01-providers) for the system that is managing your DNS. 

2. **HTTP-01** You prove ownership of the Domain by ensuring a particular file is present at a particular path. CertManager implements this creating an ingress resource to deal with the challenge. The `Certificate` `acme` configuration will have a place to define the ingress class to use for handling the challenges.


## Thoughts on Deployment Architecture

Ingress controller and CertManager set up are extra-application. They are _services_ provided by the cluster and so are not part of the application proper. The application will need them, in order to create the ingress and the application specific certificate, but the services themselves are not part of the application they are a configuration of the cluster. Not least because while these services will change depending on the cluster provider, ideally much of their use (ingress -0, certificate creation) will be independent - this is a bit of a stretch because e.g. the ingress will have to have an annotation marking the class of ingress it intends to use, but I still feel like the logic holds.

* Move the creation of the `Ingress-Nginx` to cluster creation and use probably use helm.
* Move the instancing of the cert-manager to cluster creation and also, probably, use helm.

The result is that the cluster has to have the following installed for the application to work.

* Helm/Tiller
* Ingress-Nginx
* CertManager
* Issuer or ClusterIssuer for letsencrypt

This last point is possibly the one to revisit. If it is a cluster service, the it makes most sense to create a ClusterIssuer. If, instead we want to use different issuers for different namespaces, then the issuer probably belongs to the application deployment. For the moment assume the cluster handles this and evaluate the tradeoffs 
as more is learned. 









