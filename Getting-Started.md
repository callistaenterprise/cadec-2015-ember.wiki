Welcome to the cadec-2015-ember wiki!

# Ember Tutorial
**Created by: Jonas Behmer, Stephen White, Sedina Oruc**


## Single-page application
_Add short intro for the way of working and the target app that we will build during the tutorial_

### Node.js
The way we recommend using Ember is via the ember-cli utility. It requires **[node.js](http://nodejs.org/download)**, which you can get by downloading and running the installer for your platform. There are some [additional tips for Windows users](http://www.ember-cli.com/#solving-performance-issues-on-windows).

Verify your node installation by running following commands in your command prompt:

    $ node -v
    $ npm help


#### ember-cli
Ember CLI is an Ember.js command line utility which provides a fast asset pipeline powered by broccoli and strong conventional project structure. For further reading about ember-cli visit [this](http://www.ember-cli.com) link.

Once you have Node.js installed, you can get and globally install ember-cli by opening up a command prompt and running:

    $ npm install -g ember-cli

#### Bower
Ember CLI uses the Bower package manager, making it easy to keep your front-end dependencies up to date. [npm](http://npmjs.org) is used to manage internal dependencies. So you need to get and globally install [Bower](http://bower.io), to do so you can simply run following command in your command prompt:

     $ npm install -g bower

### Chrome
For testing, debugging and code-inspecting in this tutorial we will be using Google's browser [Chrome](https://www.google.com/chrome/browser/desktop). 
#### Chrome developer tools
The Chrome Developer Tools === DevTools, are a set of web authoring and debugging tools built into Google Chrome. The DevTools provide web developers deep access into the internals of the browser and their web application. For further reading on how to enable and use please visit [this](https://developer.chrome.com/devtools) link.
##### Ember Inspector
The Ember Inspector is a plug-in for the Chrome developer tools that makes understanding and debugging of Ember.js application a snap. Please go and get it [here](https://chrome.google.com/webstore/detail/ember-inspector/bmdblncegkenkacieihfhpjfppoconhi?hl=en).