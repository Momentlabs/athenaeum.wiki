After a little experiment with Gatsby, it's time to just move on to basic React development and hosting in firebase.

# References

* [create-react-app](https://github.com/facebook/create-react-app)
* [create-react-app Usage](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md)
* [create-reacet-app Deploy](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#deployment)
* [Firebase Console](https://console.firebase.google.com/u/0/)
* [Firebase Docs](https://firebase.google.com/docs/?authuser=0)
# Development Environment and Set Up

Again, to get there quickly the front end is scaffolded with [create-react-app](https://github.com/facebook/create-react-app). Usage [documentation](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md) seems complete and is available in the README.md of the create hierarchy.

>  Node ersion v9.1.1 installed by default, this just didn't work. The current LTS is v8.12.0 so using nvm that was installed.

Basic commands
Command        | Description                                               |
---------------|-----------------------------------------------------------|
yarn/npm start | Run the app in development mode. Browse to localhost:3000 |
yarn/npm test  | Run tests in interactive watch mode                       |
yarn/npm build | Build the app for production in the `build` folder        |


# Hosting

## Setup

### Setup firebase into the React project.
To setup hosting go to the root of the landingpage git repo directory (e.g. athenaeumnb-landing)

* Create a project in fire base. In our case we added firebase to the momentlabs-jupyter project in GCP.
* download the firebaes cli: `npm install -g firebase-tools` (don't foget to point to node LTS `nvm use 8.12.0`
* init firebase: `firebase init`
   * Pick the Deploy realtime database rules, & Hosting: Configure and deploy firebae hosting sites.
   * Pick the project
   * take the default for databae hosting (database.rules.json)
   * _Change_ the public directory to `build` from public
   * Say `Yes` to Configure as single page app (rewrite all URLS rules to /index.html)
* Modify the `firebae.json` file to deal with the deployment issue. 


The last item is a [issue 2440](https://github.com/facebook/create-react-app/issues/2440) with create-reacet-app.
The fix is to insert caching headers for `service-worker.js`. This is done by modifying the `firebase.json` file as below (insert the `headers` entry).

```json
{
  "hosting": {
    ...
    "headers": [
      {"source": "/service-worker.js", "headers": [{"key": "Cache-Control", "value": "no-cache"}]}
    ]
    ...
```

The resulting firebase.json file looks something like:
```json
{
  "database": {
    "rules": "database.rules.json"
  },
  "hosting": {
    "public": "build",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ],
    "headers": [
      {"source": "/service-worker.js", "headers": [{"key": "Cache-Control", "value": "no-cache"}]}
    ]
  }
}
```
## Deploy

Deploying the site is as simple as:

* **build** with `yarn build`
* **deploy** with `firebase deploy`

