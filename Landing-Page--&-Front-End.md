After a little experiment with Gatsby, it's time to just move on to React development and hosting in firebase. In addition this will incorporate the Semantic UI React framework.

# References

* [create-react-app](https://github.com/facebook/create-react-app)
* [create-react-app Usage](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md)
* [create-reacet-app Deploy](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#deployment)
* [Firebase Console](https://console.firebase.google.com/u/0/)
* [Firebase Docs](https://firebase.google.com/docs/?authuser=0)
* [React.js](https://reactjs.org)
* [Semantic Ui](https://semantic-ui.org)
* [Semantic UI - React](react.semantic-ui.org)

# Development Environment and Set Up

## create-react

Again, to get there quickly the front end is scaffolded with [create-react-app](https://github.com/facebook/create-react-app). Usage [documentation](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md) seems complete and is available in the README.md of the create hierarchy.

>  Node ersion v9.1.1 installed by default, this just didn't work. The current LTS is v8.12.0 so using nvm that was installed.

Basic commands

Command        | Description                                               |
---------------|-----------------------------------------------------------|
yarn/npm start | Run the app in development mode. Browse to localhost:3000 |
yarn/npm test  | Run tests in interactive watch mode                       |
yarn/npm build | Build the app for production in the `build` folder        |

## semantic-ui react

Instalation is simple

```bash
 $ yarn add semantic-ui-react
```

You also need to solve the problem of getting the CSS into the site. There are a few ways to do this.
The simplest is to stick the following line in to the HTML header.
```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.3.3/semantic.min.css"></link>
```

An obvious place to put this in the create-react-app case is in the file: `public/index.html`

To start using the components have a look at the [documentation](https://react.semantic-ui.com/) which has the usual component library.

## material-ui

Another choice to try the [Material-UI](https://material-ui.com/getting-started/installation/)framework. This has fewer components than Semantic, but appears to have a bit more design choices already embedded. I'm hoping to do less CSS munging in the process.

Installation is also simple:
```bash
$ yarn add @material-ui/core
$ yard add @material-ui/icons
```
The later addes the SVG icons.

Reference the Roboto font and google icons, by placing the following line
```HTML
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:300,400,500">
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```
into the `public/index.html` file.

### Production
There is a warning on the [installation page](https://material-ui.com/getting-started/installation/#cdn)
under the CDN header that you should incorporate the UMD definitions for production and development to avoid loading the entire library.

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


