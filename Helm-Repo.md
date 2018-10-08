## Overview

We're keeping our own Helm repo for getting access to the Chart(s) for deployment. 
This document describes the pieces and procedures.

A helm repo is really just a collection of gzipped tar files with an index.yaml file that has meta-data about the files: version, dates, description etc.

Any web server can serve these up. For the moment we're using a publicly accessible git repo for this. It could just as easily be an S3 bucket, of similar on Google. This serves for now.

To update the repo with a new version of a chart (details father down):

0. Clone the Helm repo git repository.
1. Create a package of the current Chart version in the root of the git repository.
2. Create an index file which includes the new Chart version
3. Commit the new Chart version and the updated index.
4. Push the update to the git repo.

To use the repo it needs to be added to your list of Helm repos via the helm command line.

```bash
helm repo add Athenaeum https://raw.githubusercontent.com/Momentlabs/helm-repo/master
```

## Creating a new Helm repo and updating it.

We're starting from a GitHub repo called `athenaeum-repo` and a local clone, also called athenaeum-repo, of it in the master branch. For all intents and purposes, this is your Helm repo.

### Create a package of the chart in the Git repo directory

```bash
$ cd athenaeum-repo
$ helm package <path_to_repo>
```
This creates a file like: `athenaeum-0.0.2.tgz`

### Create an index 

There are two choices here, assuming that your GitHub repo is a mirror of the actual Helm repo as we are, we can simply re-create the index directly with Helm. Helm provides for an ability to merge the results of it's index operation with an existing Index, which would come in handy if you're uploading only the new chart version to an existing Heml repo. 

Stil in the repo directory
```bash
$ helm repo index .
```
This will create a file: `index.yaml`, which looks like:
```yaml
apiVersion: v1
entries:
  athenaeum:
  - apiVersion: v1
    appVersion: "1.0"
    created: 2018-10-05T15:19:09.40819704-07:00
    description: Athenaeum core platform
    digest: 2b9a98f2d554f7409f66f9b2c7b6e845037e6d1b88bd2c8aa224dfa16b575845
    name: athenaeum
    urls:
    - athenaeum-0.0.2.tgz
    version: 0.0.2
  - apiVersion: v1
    appVersion: "1.0"
    created: 2018-10-05T15:19:09.407333338-07:00
    description: Athenaeum core platform
    digest: 8f963dc56941ecf579c552058b6a8266f82421d2e93ba59fb49d459f99fb2dd9
    name: athenaeum
    urls:
    - athenaeum-0.0.1.tgz
    version: 0.0.1
generated: 2018-10-05T15:19:09.400938761-07:00
```

### Commit and push the results

As you would expect:

```bash 
$ git add .
$ git commit -m "Update Athenaeum chart to 0.0.2"
$ git push
```
The repo is now updated and ready for use.

### Configuring Helm to recognize the repo.

This assumes you've been doing all of this in the master branch of the Github repo.

You want the URL to the public raw version of the Github repo: e.g `https://raw.githubusercontent.com/Momentlabs/helm-repo/master/index.yaml`
You can select the index.yaml file in GitHub and then hit the raw button to get this form if you need to.

Then it's as simple as adding the repo to the list your local helm clients keeps.

```bash
$ helm repo add athenaeum https://raw.githubusercontent.com/Momentlabs/helm-repo/master
```

To check that all went well you can list the repo in helm.

```bash
$ hem repo list
Name        URL
stable      https://kubernetes-charts.storage.googleapis.com
local       http://127.0.0.1:8879/charts
athenaeum   https://raw.githubusercontent.com/Momentlabs/helm-repo/master
```

Then you are free to us it:
```bash
$ helm install --name staging athenaeum/athenaeum
```
## Development, Staging, Production

Two repo's are currently in use from the same github tree, leveraging different branches.: `staging` and `master`.
The are available at:

|Environment | branch  | raw url for helm access |
|------------|---------|-------------------------|
| staging    | staging | https://raw.githubusercontent.com/Momentlabs/helm-repo/staging
| production | master  | https://raw.githubusercontent.com/Momentlabs/helm-repo/master

Developer workflow tends to reference one on of these as appropriate. In the case of development on the helm deployment code itself, then a local copy is referenced until testing starts to leverage the staging environment.







