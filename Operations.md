# Operations
This is being run Google Kubernetes Engine (GKE). We'll be running a single Jupyterhub Instance on each Kubernetes Cluster (that is the current thinking). We're using Helm as much for the templating as anything else. This started from the very good work at [Zero-to-Jupyterhub](https://zero-to-jupyterhub-with-kubernetes.readthedocs.io/en/latest/). For any number of reasons it was important to rebuild from the ground up.

The basic operational elements are
* Cluster Provisioning including Helm
* Images and Image Build
* Jupyterhub Configuration
* Kubernetes Architecture and Configuraiton
* Application Provisioning


## Athenaeum Cluster Provisioning
Cluster set up is now managed by terraform. The repo: https://github.com/Momentlabs/athenaeum-terraform has the current setup. It's dependent on a cluster building module at: https://github.com/Momentlabs/terraform-modules. The readme in the athenaeum repo has instructions but here is a short vesion:

### Requirements and Set Up
You need glcoud and kubectl installed, as the terraform modules make use of these locally. You will also need to download credentials to run gcloud. This is describe in the Terraform for GCP [documentation](https://www.terraform.io/docs/providers/google/index.html), and you can do this directly in the [gcp console]( https://console.cloud.google.com/apis/credentials/serviceaccountkey). As written the terraform modules expect the credentials to be provided in a json file account.json. Where they are located can be modified in the appropriate main.tf file.

You will also want a clone of the athenaeum-terraform repo from above.

### Provision a cluster
To begin cd into the root the athenaeum-terraform repo. You can build a 'custom cluster' directly from the root repo. There are three clusters configurations already set up for: testing, staging, production. To use any one of those cd directly into one of those directories.

Once provisioned a gke cluster will be set up and provisioned with Helm (this is the default, and you can opt out of this). The current set up is

|Directory  | Environment  | Zone  | Machine Type | Node Count
|-----------|:------------:|:-----:|:------------:|-----------:|
|root | na | na | na | na | na |
| testing | testing | us-west1-b | n1-standard-1 | 3
| staging | staging | us-west1-c | n1-standard-1 | 3
| production| production | us-west1-a | n1-standard-4 | 3|

These clusters will only be provisioned by default with node permissions:
```
https://www.googleapis.com/auth/compute
https://www.googleapis.com/auth/devstorage.read_only
https://www.googleapis.com/auth/logging.write
https://www.googleapis.com/auth/monitoring
```
These are the minimum and should be enough. If you need anymore this can be provisioned too, see the source for the gke module in the second repo above.

#### Custom Cluster
The repo is set up to support building a cluster directly from the root of the repo, in which case you'll be asked to provide some cluster configuration information when you actually provision, you'll need to know:

|Variable | Description | Example |
|------------------------------|----------------------------------------------|:---------------------:|
| **environment** | Name of the cluster environment | testing |
| **cluster zone** | GCP zone for the cluster | us-west1-c |
| **cluster machine type** | GCP VM type for cluster nodes |ft-micro, or n1-standard |
| **cluster initial node count** | Number of nodes to run in the cluster | 3 |

You will not be asked for, but should configure as appropriate in the main.tf file (there are defaults there, which may not work for you) prior to moving on:

| Variable | Description | Example |
|------------------------------|----------------------------------------------|:---------------------:|
| **admin user** | The gcloud user for the account for the cluster | david@momentlabs.io |
| **cluster project** | The gcloud project you where you will run the cluster | momentlabs-jupyter |
| **google creds file** | The file with your creds (see above) | account.json |

#### Provision
Once you've picked an environment directory: root to role your own, testing, staging, or production, you issues the following commands to provision a cluster:

```
> terraform init
> terraform plan
> terraform apply
```

Strictly speaking the plan is not necessary, you could go straight from init to apply, but if something is not quite configured right the plan command is a useful check. Plan does an sort of dry run based current state and tells you what terraform would do if it was going to apply right now.
You will be required to type "yes" during apply before terraform actually commits to provisioning resources. 

#### Quick Test
Here are a few tests you can run.

Look for the cluster
* ```gcloud container clusters list``` You should see a new cluster listed there.
*  ```kubectl get nodes``` You should see the nodes you created

Look at Helm
* ```kubectl get svc --namespace kube-system``` You should see a service called tiller-deploy there.
* ```helm version``` This should give you version for both local and on the server.
* ```helm list``` This will come up empty - as it should. If it doesn't error that means it's working.

At this point the cluster is ready for use.

# Images
We're using the Google Cloud Build infrastructure for build and as much CDI as we can reasonably get out of it - no reason that I can see at this point that it we don't do most of it from this.

## Image List

We are basing our Jupyterhub on the Dockerhub images that the Jupyterhub team creates. It seems as good as any choice at this point.

We're keeping our own images on Google Container Registry, gcr.io. Images there are referenced as
```
gcr.io/<GCP_PROJECT_ID>/
```


|Image|Description|
|----------------------------------------------|--------------------------------------------|
| jupyterhub/jupyterhub | Base jupyterhub image from the Jupyter team |
| gcr.io/momentlabs-juptyterhub/athenaeum-hub | Deployable image for the hub. | 

### Image: athenaeum-hub
This is the basic jupyterhub image. We add to it a configuration file, which reads from the ConfigMap we'll create to dynamically update, which implies significant modifications to the normal jupyterhub configuration file (thanks again [zero-to-jupyterhub](https://zero-to-jupyterhub-with-kubernetes.readthedocs.io/en/latest/)). 

In addition to the configuration file we've needed to add a modification to the stock OAuthenticator to deal with logout issues with the Auth0 implementation - it doesn't work.

## Building an Image

The Google Cloud Build (gcb).













