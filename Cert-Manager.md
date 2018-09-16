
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




