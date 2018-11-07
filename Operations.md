# Operations
This is being run Google Kubernetes Engine (GKE). We'll be running a single Jupyterhub Instance on each Kubernetes Cluster (that is the current thinking). We're using Helm as much for the templating as anything else. This started from the very good work at [Zero-to-Jupyterhub](https://zero-to-jupyterhub-with-kubernetes.readthedocs.io/en/latest/). For any number of reasons it was important to rebuild from the ground up.

The basic operational elements are
* Cluster Provisioning including Helm
* Images and Image Build
* Jupyterhub Configuration
* Kubernetes Architecture and Configuration
* Application Provisioning

## Athenaeum Cluster Provisioning
Cluster set up is now managed by terraform. The repo: https://github.com/Momentlabs/athenaeum-terraform has the current setup. It's dependent on a cluster building module at: https://github.com/Momentlabs/terraform-modules. The readme in the athenaeum repo has instructions but here is a short vesion:

### Requirements and Set Up
You need glcoud and kubectl installed, as the terraform modules make use of these locally. You will also need to download credentials to run gcloud. This is describe in the Terraform for GCP [documentation](https://www.terraform.io/docs/providers/google/index.html) and [getting started](https://www.terraform.io/docs/providers/google/getting_started.html#adding-credentials), and you can do this directly in the [gcp console]( https://console.cloud.google.com/apis/credentials/serviceaccountkey). As written the terraform modules expect the credentials to be provided in a json file account.json. Where they are located can be modified in the appropriate main.tf file.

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
After the final apply you should see something like:
```
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:

cluster_endpoint = 35.227.166.190
cluster_name = athenaeum-notebooks-staging-1
description = staging cluster for athenaeum-notebooks #1
initial_node_count = 3
machine_type = n1-standard-1
```

You only need to do the init once, or anytime you need to update the module references (if you change the momentlabs/gke module then you may have to `rm -rf .terraform && terraform init`). 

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

At this point, the cluster is ready for use, except it doesn't do HTTPS termination.

### Ingress and HTTPS Termination

We are using the `nginx-ingress controler` for HTTPS termination and the `CertManager` configured for Let's Encrypt to provide and manage TLS certs. Set up for this is not currently baked into the terraform configuration so is done by hand. Fortunately it's quite easy. 

In the root directory of our terraform repo is a `makefile` that does the installation of `nginx-ingress`, `CertManager` and the CertManager `Issuer` for Let's Encrypt. The steps are:

1. Install the nginx-ingres controller onto the cluster using helm:
```bash
$ helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true
```
2. Install the CertManager controller onto the cluster using helm:
```bash
$ helm install --name cert-manager --namespace kube-system stable/cert-manager
```
3. Install a CertManager `Issuer` configured for Let's Encrypt into the cluster.
```bash
kubectl create -f issuer-le-production.yaml
```

The `Issuer` configuration looks like:

```yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: Issuer
metadata:
    name: letsencrypt-production
    namespace: default
spec:
    acme:
        server: https://acme-v02.api.letsencrypt.org/directory
        email: operations@momentlabs.io
        privateKeySecretRef:
            name: letsencrypt-production
        http01: {}
```

At this point certificates can be created as described in the CertManager documentation ([docs](https://cert-manager.readthedocs.io/en/latest/index.html), [GitHub](https://github.com/jetstack/cert-manager/blob/release-0.5/docs/index.rst)). In addition, have a look at the [CertManager overview](https://github.com/Momentlabs/athenaeum/wiki/Cert-Manager) for some instructions on how we're using it. Finally, the current Athenaeum helm chart supports and describes creating the appropriate Certificates.

# Images
We're using the Google Cloud Build infrastructure for build and as much CDI as we can reasonably get out of it - no reason that I can see at this point that it we don't do most of it from this.

## Image List

We are basing our Jupyterhub on the Dockerhub images that the Jupyterhub team creates. It seems a better 
choice than building up our own images. This could change.

We're keeping our own images on Google Container Registry, gcr.io. Images there are referenced as
```
gcr.io/<GCP_PROJECT_ID>/<BASE_IMAGE_NAME>
```
|Image|Description|
|----------------------------------------------|--------------------------------------------|
| jupyterhub/jupyterhub | Base jupyterhub image from the Jupyter team |
| gcr.io/momentlabs-juptyterhub/athenaeum-hub | Deployable image for the hub. | 

### Image: athenaeum-hub
This is the basic jupyterhub image. We add to it a configuration file, which reads from the ConfigMap we'll create to dynamically update, which implies significant modifications to the normal jupyterhub configuration file (thanks again [zero-to-jupyterhub](https://zero-to-jupyterhub-with-kubernetes.readthedocs.io/en/latest/)). 

In addition to the configuration file we've needed to add a modification to the stock OAuthenticator to deal with logout issues with the Auth0 implementation - the standard OAuthenticator doesn't handle logouts correctly for Auth0.

## Building an Image

[Google Cloud Build](https://cloud.google.com/cloud-build/docs/) (GCB) is, essentially, a tool for running a string of docker containers with a persistent storage in a source volume-mounted to /workspace and a docker server that persists as collection of containers run as specified in a  build script. 

### GCB Features
* YAML based configuration scripts
* Build steps captured in docker Images
* Shared volume between build steps mounts as /workspace
* Shared Docker server providing caching of generated docker images between build steps
* Special configuration syntax for publishing docker images to gcr at the end of a build script from images generated by previous steps.
* CLI for submitting build jobs from a local machine, including local configuration files
* CLI for doing a local build in a locally hosted docker
* CLI single line command for building and publishing to gcr an image from a local Dockerfile.
* Trigger of a build script from github updates to specific files in specific branches
* Ability to cache docker layers from previously pulled image.
* Leverage cloud storage for caching artifacts and intermediate results.
* Customize the build VM size.
* Configuration to enable concurrency selection in execution of build steps.
* Predefined and custom variables for dynamically configuring build steps.

Clearly this is completely focused around container based operations and workflow, which works for us.

### Image names and tags

Images are kept in GCR. This means that the image name will have the following strucutre:
```
gcr.io/<GCP_PROJECT_NAME>/<BASE_IMAGE_NAME>:TAG
```

We currently are tagging images with the git metadata branch name from the repo where the Dockerfile image is kept. We use both branch name and the short SHA of the commit that we're building. So for example, if we're building the image: gcr.io/momentlabs-jupyter/athenaeum-hub, we will get an image with the following tags:
```
gcr.io/momentlabs-jupyter/athenaeum-hub:latest
gcr.io/momentlabs-jupyter/athenaeum-hub:staging
gcr.io/momentlabs-jupyter/athenaeum-hub:90f2687
```
These all refer to the same image just made from the Dockerfile for athenaeum-hub off the staging branch of the commit with short SHA 90f2687.

### Building images

#### Build structure and cli builds

There are two files that we currently use to manage image creation a `Makefile` and a `cloudbuild.yaml`. The `Makefile` captures the `gcloud builds submit` command and it's variable setting for submitting the image-build from a local machine, but running on GCP VMs. The `cloudbuild.yaml` file captures the builds steps and the incorporation of variables to implement the above naming and tagging scheme.

To run a build, from the build directory, say images/Athenaeum-hub
```
> make
```

In addition to this you can run a build on your local docker installation - not on GCP VMs. Instructions can be found here in the [GCP Docs](https://cloud.google.com/cloud-build/docs/build-debug-locally). This is particularly useful for debugging.

#### Git triggered builds

GCB allows for submitting builds based on git based triggers from Google Cloud Source Repository, Bitbucket, and GitHub. The details are discussed in the [GCB docs](https://cloud.google.com/cloud-build/docs/running-builds/automate-builds). This is currently being driven from the [GCB Triggers Console Page](https://console.cloud.google.com/cloud-build/triggers).

Currently this is set up by triggering on any branch that updates the Docerkfile or the cloudbuild.yaml file for athenaeum-hub. When one of those files are triggered, then the repo is pulled from the appropriate branch and the build is execute from the root of the repo. Our current cloudbuild.yaml requires that a couple of variables are set to implement the image scheme described above.

|Variable|Description|Example Value|
|--------|-------------|------------------|
| **_Dockerfile** | Directory, relative to the root of the repo for the Dockefile | groundup/images/athenaeum-hub|
| **_IMAGE** | Base name of the image | athenaeum-hub |

Unfortunately, GCP Triggers is still in beta and so there is no command line to set-up any of this. It has to be done through the console or the REST API. This configuration obviously needs to be kept as some kind of code, so either the cli comes along in a reasonable time, or we write some code to tickle the REST API. It probably makes sense to augment the terraform GCP plugin to set these up.

## Pre-pulling images
This is not exactly related to provisioning a cluster, but it is related to images and this seemed as good a place as any to put this.

The issue is with notebook startup. Some of the notebook images can be quite large and so take a long time to download (e.g. jupyter/datascience-notebook was taking 6-8 minutes). This can cause timeouts and otherwise make the user experience unpleasant, so downloading this early and as new nodes are added is a good idea.

There are a couple of sources of knowledge about this a codefresh [blog-post](https://codefresh.io/kubernetes-tutorial/single-use-daemonset-pattern-pre-pulling-images-kubernetes/) and the Jupyterhub source for [image puller templates](https://github.com/jupyterhub/zero-to-jupyterhub-k8s/tree/master/jupyterhub/templates/image-puller).

The consensus on this is

1. Use a [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) to get the functionality on all nodes.
2. Deal with the fact that a deamon is always running in kubernetes land by running the Google (pause container](https://github.com/kubernetes/kubernetes/tree/master/build/pause) as the main container in the Deamon and do the pulls as [Init Containers] (https://kubernetes.io/docs/concepts/workloads/pods/init-containers/). This seems like a hack that may get us into trouble at some point, but I'm willing to go along for now.
3. You have a choice of how to execute the pull, either use a docker pull command with the docker image, or run image you want to pull with a command of something like `/bin/sh -c echo "Pull Complete"`. The Z2JH guys went with the later, and I kind of like that too.

Here is an example `DeamonSet` pulling the `jupyter/datascience-notbook` image.

```yaml
apiVersion: apps/v1beta2
kind: DaemonSet
metadata:
  name: prepull
spec:
  selector:
    matchLabels:
      name: prepull
  template:
    metadata:
      labels: 
        name: prepull
    spec:
      initContainers:
      - name: prepull
        image: jupyter/datascience-notebook
        imagePullPolicy: IfNotPresent
        command: 
          - /bin/sh
          - -c
          - echo "Pulling complete"
      containers:
        - name: pause
          image: gcr.io/google_containers/pause
```

To support a list of images, simply repeat the initContaines block for each image you want. Practically this is probably best set up as a Helm template and using the go template language to do the multiple images from a list.
That said and while this works for the current case, it seems to me like perhaps we're taxing Helm here. There is something somewhat dynamic going on here and I can imagine an actual daemon running on each node that is doing pre-pulling either from a file that may change from time-to-time or with configuration from a REST API. Particularly if we allow users to configure which images they are going to have available to them. This will be for another day though.

### Helm Updates

The Z2H folks have gone the whole hog with a pre-puller that is Helm aware. Essentially it works with the daemon set and the helm [hooks](https://github.com/helm/helm/blob/master/docs/charts_hooks.md) to ensure that the images are pulled before an install or upgrade loads resources into Kubernetes. A Helm hook is, practically, a manifest describing a resource and augmented with annotations that specify the lifecycle hook to apply the manifest. A common pattern is to use a Kubernetes [Job](https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/) annotated with say the helm pre-install hook. Tiller will look for the `Job` to run to completion before moving forward with loading resources. There's more machinery described in the Hook reference.

This looks like a good idea.

## Notebook images

This is an evolving topic. 

As a start the Jupyter project maintains a collection of docker-stacks ([git](https://github.com/jupyter/docker-stacks)[docs](https://jupyter-docker-stacks.readthedocs.io/en/latest/). The `jupyter/datascience-notebook` is a particular, though large, sweet spot. This image is so big, that unless a `start_timeout` is of more than about 6 minutes startup will fail if the image isn't already available on the node. Thus pre-pull becomes a must. The aim is to rely on these images as much as we can.

### User choice

For now, the system will provide the user some small choice through the KubeSpawner `profile_list`. The idea is to provide a simple notebook which will load very quickly, a datascience based notebook, and a datascience notebook that defaults to a jupyter labs interface, and a datascience notebook with a python 2 option.

### Jupyterlab

Jupyterlab ([git](https://github.com/jupyterlab), [docs](https://jupyterlab.readthedocs.io/en/stable/)) is a next generation web based interface for Jupyter. The experience is very nice and is built on a javascript extensibility framework, making it particularly amenable to change and feature addition. One particular problem with the classic UI is that the logout button doesn't hit the logout REST API. 

There is a good reason to try and only support logging into Jupyterlab by default. You can always get a classic look if you want to.

There is one issue with the default Jupyterlab support, it doesn't give you access to the Jupyterhhub home. There is an extension that provides a hub menu that gets you that and a logout item (which it isn't clear works out-of-box with Auth0). If you set the KubeSpawner CMD option to `[jupter-labhub]` you get the right results. This requires that you build a new image with the extension installed.

The dockerfile to support the extension is pretty simple and right here:

```Dockerfile
ARG VERSION=610bb8b938db
FROM jupyter/datascience-notebook:${VERSION}

# Set up a Python 2.7 kernel
# RUN conda create -n py27 python=2.7 ipykernel
RUN jupyter labextension install @jupyterlab/hub-extension

CMD ["jupyter", "labhub"]
```

> It Turns out that there is a "feature" of KubeSpawner that doesn't support the KubeSpawner option to default to lab. The workaround/fix is to set the CMD option to something, which will then take into account the lab option. 

Here is an example of the `profile_list` entry for a hub enabled notebook:
```
    - display_name: 'JupyterLab: jupyter/datascience-notebook'
      description: "Start with Jupterlab interface: Featurefull Python 3 datascience platform including support for R."
      kubespawner_override:
        image_spec: 'gcr.io/momentlabs-jupyter/datascience-notebook'
        cmd: [jupyter-labhub]
        cpu_limit: 0.2
        mem_limit: "512M"
```

### Python 2

In summer of 2017, the docker-stacks folks determined to stop supporting Python 2 ([432](https://github.com/jupyter/docker-stacks/issues/432), [433](https://github.com/jupyter/docker-stacks/pull/433), [440](https://github.com/jupyter/docker-stacks/issues/440), and [roadmap note](https://github.com/jupyter/roadmap/blob/master/accepted/migration-to-python-3-only.md)), the docker-stacks folks removed the python 2 kernel support. The last tag git in the repo to support python 2 is: `82b978b3ceeb`. These are also promulgated to the DockerHub repository. So jupyter/datascience-notebook:82b978b3ceeb should support Python 2. In an experiment, it appears it can't just be run unchanged and work.

Alternatively, we can add Python 2 support to an existing stack. Most likely its the datascience-notebook.
There are recipes for this, but it appears to be that it's tricky and it changes over time, so tieing to a particular release of the parent stack will be important.

The recpipe for this, outlined in the dockerfile below, installs a Python 2 kernel into the standard datascience noteobook. What it doesn't do, is install all of the packages (e.g. Pandas, numpy etc.), that will have to be done separately, if it gets done at all.

```Dockerfile
ARG VERSION=610bb8b938db
FROM jupyter/datascience-notebook:${VERSION}

# Create a Python 2.x environment using conda including at least the ipython kernel
# and the kernda utility. Add any additional packages you want available for use
# in a Python 2 notebook to the first line here (e.g., pandas, matplotlib, etc.)
RUN conda create --quiet --yes -p $CONDA_DIR/envs/python2 python=2.7 ipython kernda ipykernel && conda clean -tipsy

USER root

# Create a global kernelspec in the image and modify it so that it properly activates
# the python2 conda environment.
RUN $CONDA_DIR/envs/python2/bin/python -m ipykernel install && $CONDA_DIR/envs/python2/bin/kernda -o -y /usr/local/share/jupyter/kernels/python2/kernel.json

USER $NB_USER
```

# Updating the HELM Repo

The overview of how we manage a Helm repo is described [here](https://github.com/Momentlabs/athenaeum/wiki/Helm-Repo). The Hem repos use Google Cloud Storage for storage and HTTP service.

The steps we take to update a Helm repo  are:

1. Create a package of the new chart version with `helm package`.
2. Pull a copy of the current Helm repo's Index file (index.yaml) to the local filesystem - essentially `gsutil cp`.
3. Update the local index with the new Chart version information - merging the chart into the old index file with `helm repo index --merge`.
4. Push the new index and chart into the rep - also a `gsutil cp`.

There are two two Hem repos configure for use:

Repo                         | Environment    | Associated Git Branch |
-----------------------------|----------------|-----------------------|
gs://momentlabs-helm-master  | Production     | master                |
gs://momentlabs-helm-staging | Staging        | staging               |

The automation to support this is lives in two files in the main athenaeum git repo: [Makefile](https://github.com/Momentlabs/athenaeum/blob/master/Makefile) and [cloudbuild.yaml](https://github.com/Momentlabs/athenaeum/blob/master/cloudbuild.yaml).

The whole thing is handled with Google Cloud Builds. 

To build from a local copy of the repo simply run the make. This will execute a Cloud Build job, defined by the `cloudbuild.yaml` file in the root of the repo. This is useful for testing into a staging repo.

```bash
$ make
```

> **NOTE** If you run the build locally from a branch that is not staging or master the build will fail. Master and Staging are the only two Helm repos supported. There not really good reason to create a dev or other repo as you can always run the Helm command with a local version of the Helm charts. If the Helm repo handled tagging we could probably get away with a single repo.

In addition to manual update, Cloud Build has [triggers](https://console.cloud.google.com/cloud-build/triggers?project=momentlabs-jupyter) set up so that an update to the github repo which updates the Helm files in ./atheneaeum/**, ./Makefile, or ./cloudbuild.yaml file, will cause a build and update to the appropriate associated Helm repo.

> **TODO** Currently triggers are managed from the GCP console. There is no CLI for this, though it looks like there is a REST API that could be used. Somehow this needs to be fixed so that the trigger configuration is in the github repo.

# Monitoring Builds

GCP Cloud build Automatically sets up a GCP pub/sub topic and publishes notifications to it. In the current case the topic is: `projects/momentlabs-jupyter/topics/cloud-builds`. There is also what seems to be durable notification in the Build History page on the GCP site.

To get the Pub/Sub notifications you have to set up a subscription. We're following a [tutorial] (https://cloud.google.com/cloud-build/docs/configure-third-party-notifications) to pump the notifications into a slack channel. Better would be to also store these into some durable and queryable storage: eg. GCP DataStore, GCP Cloud Storage files, Amazon S3, or possibly GCP Big Table.

### Slack Monitoring

For now the slack integration integration goes like this:

1. Get a Slack Web hook id.
2. Create a bucket in Cloud Storage to 'stage your Cloud Functions files'
3. Write a javascript function takes notifications, parses and decodes and sends the along to slack.
4. Create a subscription to the Pub/Sub topic as a trigger by deploying the function above.
5. Whenever GCP Cloud Build sends a message the functions picks it ups processes it and sends it to slack.

#### GS Cloud Functions to accept Pub/Sub updates.

We create two files: `index.js` and `package.json` for this.

```javascript
const IncomingWebhook = require('@slack/client').IncomingWebhook;
const SLACK_WEBHOOK_URL = "[SLACK_WEBHOOK]"

const webhook = new IncomingWebhook(SLACK_WEBHOOK_URL);

// subscribe is the main function called by Cloud Functions.
module.exports.subscribe = (event, callback) => {
 const build = eventToBuild(event.data.data);

// Skip if the current status is not in the status list.
// Add additional statues to list if you'd like:
// QUEUED, WORKING, SUCCESS, FAILURE,
// INTERNAL_ERROR, TIMEOUT, CANCELLED
  const status = ['SUCCESS', 'FAILURE', 'INTERNAL_ERROR', 'TIMEOUT'];
  if (status.indexOf(build.status) === -1) {
    return callback();
  }

  // Send message to Slack.
  const message = createSlackMessage(build);
  webhook.send(message, callback);
};

// eventToBuild transforms pubsub event message to a build object.
const eventToBuild = (data) => {
  return JSON.parse(new Buffer(data, 'base64').toString());
}

// createSlackMessage create a message from a build object.
const createSlackMessage = (build) => {
  let message = {
   text: `Build \`${build.id}\``,
    mrkdwn: true,
    attachments: [
      {
        title: 'Build logs',
        title_link: build.logUrl,
        fields: [{
          title: 'Status',
          value: build.status
        }]
      }
    ]
  };
  return message
}
```

```JSON
{
  "name": "google-container-slack",
  "version": "0.0.1",
  "description": "Slack integration for Google Cloud Build, using Google Cloud Functions",
  "main": "index.js",
  "dependencies": {
    "@slack/client": "3.9.0"
  }
}
```

#### Deploying the function

Here' we create a function as a subscription to the topic. The bucket we created will be used to 'stage' the function.

We'll use the following makefile for the deploy

```Makefile
BUCKET = gs://momentlabs-jupyter_cloudbuild/
TOPIC = cloud-builds

default: 
	gcloud beta functions deploy subscribe --stage-bucket ${BUCKET} --trigger-topic ${TOPIC}
```

### Our Special Modifications

The information provided in a GCP Cloud Build generated event about the build is enacpsulated in the build object described [here](https://cloud.google.com/cloud-build/docs/api/reference/rest/v1/projects.builds#Build.Source). It turn out not to be everything you'd want to make it easy to see what's going.

At build time the build configuration file is provided with useful information like the git repo name, the branch name, the SHA via variables available to the `cloudbuild.yaml` file. The list is [here](https://cloud.google.com/cloud-build/docs/configuring-builds/substitute-variable-values). Unfortunately not all of that information is always provided in the build event. So we cheat. In the `cloudbuild.yaml` file you can configure environment variables to be passed into the container that is being run for a step. So we configure the following environment variables into the _first build step_. Every build needs at least one step; right?

* BUILD_NAME
* BRANCH_NAME
* REPO_NAME
* BUILD_DESCRIPTION

Example `cloudbuild.yaml`

```yaml
steps:
- name: 'gcr.io/cloud-builders/docker'
  args: [ 'build', '-t', 'gcr.io/$PROJECT_ID/$_IMAGE', '$_DOCKERFILE']
  env: 
  - 'BUILD_NAME=$_IMAGE Docker Image Build'
  - 'BRANCH_NAME=${BRANCH_NAME}'
  - 'REPO_NAME=${REPO_NAME}'
  - 'BUILD_DESCRIPTION=Image build for `${_IMAGE}` and push to container repository gcr.io/$PROJECT_ID'
- name: 'gcr.io/cloud-builders/docker'
  args: [ 'tag', 'gcr.io/$PROJECT_ID/$_IMAGE', 'gcr.io/$PROJECT_ID/$_IMAGE:$BRANCH_NAME' ]
- name: 'gcr.io/cloud-builders/docker'
  args: [ 'tag', 'gcr.io/$PROJECT_ID/$_IMAGE', 'gcr.io/$PROJECT_ID/$_IMAGE:$SHORT_SHA' ]
images:
- 'gcr.io/$PROJECT_ID/$_IMAGE'
- 'gcr.io/$PROJECT_ID/$_IMAGE:$BRANCH_NAME'
- 'gcr.io/$PROJECT_ID/$_IMAGE:$SHORT_SHA'
substitutions:
  _DOCKERFILE: images/athenaeum-hub
  _IMAGE: athenaeum-hub
```

> In the template for this, the _DOCKERFILE and the _IMAGE substitutions need to be filled out. The templates are otherwise good to go. The substitutions are put into the cloudbuild file to have a single source of truth for these values. The could go into the cloudbuild UI for the trigger itself, but that would only introduce a path for errors.

The GCP Function that reads the events, searches the build record (which does provide details about the steps) for these variables and displays appropriately.










