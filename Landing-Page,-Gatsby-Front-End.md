# Landing Page

### References
* [Gatsby Docs](https://www.gatsbyjs.org/docs/)
* [Gatsby Tutorial](https://www.gatsbyjs.org/tutorial/part-one/)
* [Netflify docs](https://www.netlify.com/docs/)

The development is leveraging the Gatsby workflow, which is essentially a bunch of boilerplate and configuration around a react development. The [gatsby](https://www.gatsbyjs.org/tutorial/part-one/) tutorials were valuable in getting started.

Deployment is handled by Netlify, the [docs](https://www.netlify.com/docs/) are useful here too.

## Gatsby Overview

Gatsby is a static site generator that is built on react. It has a collection of predefined React objects and plugin support to credibly give you a fully react based static site and templating environment. This includes an interesting data customization layer. As an aside netlify also supports a bunch of CMS plugins to make a static sight and CMS actually work.

Gatsby is a CLI too. The [getting started tutorial](https://www.gatsbyjs.org/docs/) is also helpful.

Install and help
```bash
$ npm install --global gatsby-cli
$ gatsby --help
Usage: gatsby <command> [options]

Commands:
  gatsby develop                   Start development server. Watches files,
                                   rebuilds, and hot reloads if something
                                   changes
  gatsby build                     Build a Gatsby project.
  gatsby serve                     Serve previously built Gatsby site.
  gatsby info                      Get environment information for debugging and
                                   issue reporting
  gatsby new [rootPath] [starter]  Create new Gatsby project.

Options:
  --verbose      Turn on verbose output               [boolean] [default: false]
  --no-color     Turn off the color in output         [boolean] [default: false]
  -h, --help     Show help                                             [boolean]
  -v, --version  Show version number                                   [boolean]
```

Create a new site and start working
```bash
gastby new mysite
cd mysite
gatsby develop
```

Gatsby `develop` then starts up a local server and file watcher in the project that can be found at localhost:8000. So editing any pages there will cause the browser to reload with changes. It's a fairly robust development environment. This is really all you need to know to get started.

There is a bunch of gatsby configuration information that is described [here](https://www.gatsbyjs.org/docs/gatsby-config/)

Finally, the current website was built from a template by HTML5 UP called [Photon](https://codebushi.com/gatsby-starters/): [Preview](http://gatsby-photon.surge.sh/) and [Github](https://github.com/codebushi/gatsby-starter-photon).

