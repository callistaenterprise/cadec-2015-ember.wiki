Welcome to the cadec-2015-ember wiki!

# Ember Tutorial
**Skapad av : Jonas Behmer, Stephen White, Sedina Oruc**

describe infrastructure setup with ember-cli generator, node-npm and bower

## Single-page application
_If you download the Ember Starter Kit, you can use Ember in a manner similar to other JavaScript libraries. With this approach, you'll use global constants to refer to all of your classes and script tags to hold templates. This might be okay when you're first getting started, but globals quickly make things more confusing when you introduce a codebase to a team. It also means you're on your own if you want to use CSS preprocessing like Less or Sass, minify code, compress images, et cetera. This article does not use this approach, so if you want to read more about it I recommend checking out the Ember Guides._

### Node.js
The way we recommend using Ember is via the ember-cli utility. It requires **[node.js](http://nodejs.org/download)**, which you can get by downloading and running the installer for your platform. There are some [additional tips for Windows users](http://www.ember-cli.com/#solving-performance-issues-on-windows).

Verify your node installation by running this command in your command prompt:

    $ node -v


#### ember-cli
Once you have node installed, you can get **[ember-cli](http://www.ember-cli.com)** by opening up a command prompt and running:

    $ npm install -g ember-cli

### Chrome
For testing, debugging and code-inspecting in this tutorial we will be using Google's browser [Chrome](https://www.google.com/chrome/browser/desktop). 
#### Chrome developer tools
The Chrome Developer Tools === DevTools, are a set of web authoring and debugging tools built into Google Chrome. The DevTools provide web developers deep access into the internals of the browser and their web application. For further reading on how to enable and use please visit [this](https://developer.chrome.com/devtools) link.
##### Ember Inspector
The Ember Inspector is a plug-in for the Chrome developer tools that makes understanding and debugging of Ember.js application a snap. Please go and get it [here](https://chrome.google.com/webstore/detail/ember-inspector/bmdblncegkenkacieihfhpjfppoconhi?hl=en).