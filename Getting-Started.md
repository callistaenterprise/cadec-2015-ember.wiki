Welcome to the cadec-2015-ember wiki!

# Ember Tutorial - Single Page Application
**Created by: Jonas Behmer, Stephen White, Sedina Oruc**


## Getting started with Ember.js
In this part of our tutorial we will focus on establishing your local development environment, and to do so you will need to install several tools. 

Please continue by following the steps below.

### 1. Node.js
The way we recommend using Ember is via the ember-cli utility. It requires **[node.js](http://nodejs.org/download)**, which you can get by downloading and running the installer for your platform. There are some [additional tips for Windows users](http://www.ember-cli.com/#solving-performance-issues-on-windows).

Verify your node installation by running following commands in your command prompt:

    node -v
    npm help

#### 1.1 Setup Node.js and Npm behind a corporate web proxy
For those who are behind a corporate web proxy, setting up Node.js and using npm must include proxy configuration settings. Npm uses a configuration file and it can be added to via the command line.

To configure npm with your corporate proxy settings use following command-patterns in your command prompt( Observe! "login", "pass", "host" and "port" mu be replaced with your data):
      
      npm config set proxy http://login:pass@host:port
      npm config set https-proxy http://login:pass@host:port

Verify your settings by running:

     npm config get proxy

#### 1.2 Ember CLI
Ember CLI is an Ember.js command line utility which provides a fast asset pipeline powered by broccoli and strong conventional project structure. For further reading about ember-cli visit [this](http://www.ember-cli.com) link.

Once you have Node.js installed, you can get and globally install ember-cli by opening up a command prompt and running:

    npm install -g ember-cli

#### 1.3 Bower
Bower is a package manager for the web. Bower makes it easy to manage dependencies in your application including Ember and Ember Data.
Ember CLI uses the Bower package manager, making it easy to keep your front-end dependencies up to date.
So you need to get and globally install [Bower](http://bower.io), to do so you can simply run following command in your command prompt:

     npm install -g bower

Verify your installation by running:

     bower --help

##### 1.3.1 Bower behind a proxy
Bower has the same problem as npm/node when run behind a corporate firewall.  As a result you will probably need to set proxy settings to enable Bower to reach the internet of which there are a number of variants.  
* first try just setting the following environmnet vars :
   * SET HTTP_PROXY=http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport
   * SET HTTPS_PROXY=http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport
* You may also need to set up git to use https instead of ssh and your proxy :
  * git config --global url."http://".insteadOf git://
  * git config --global http.proxy http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport
  * git config --global https.proxy http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport
* And finally if your still having problems then you may need to edit your .bowerrc files for each project with the following :
```
{
    "proxy":"http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport",
    "https-proxy":"http://<yourusername>:<yourpassword>@yourproxyserver:yourproxyport"
}
```

### 2. Git
Git is a free and open source distributed version control system. During this tutorial you will need Git for following reasons: to get code from our Github repository and to be able to run Bower. 
Download and install Git for your operating system from [here](http://git-scm.com/).

### 3. Chrome
For testing, debugging and code-inspecting in this tutorial we will be using Google's browser [Chrome](https://www.google.com/chrome/browser/desktop). 

#### 3.1 Chrome developer tools
The Chrome Developer Tools === DevTools, are a set of web authoring and debugging tools built into Google Chrome. The DevTools provide web developers deep access into the internals of the browser and their web application. For further reading on how to enable and use please visit [this](https://developer.chrome.com/devtools) link.

##### 3.1.1 Ember Inspector
The Ember Inspector is a plug-in for the Chrome developer tools that makes understanding and debugging of Ember.js application a snap. Please go and get it [here](https://chrome.google.com/webstore/detail/ember-inspector/bmdblncegkenkacieihfhpjfppoconhi?hl=en).

Having the Ember inspector enabled in yur Chrome browser you should be able to see it within the Developer-tools. 

[[images/Setup_Chrome_Ember_inspector.png]]

### 4. MongoDB
MongoDB is an open-source document database, and the leading NoSQL database. In this tutorial we will use MonogoDB for persistence within our REST back-end.

Download and install MongoDB for your operating system from [here](http://docs.mongodb.org/manual/installation/).

Verify your installation by running following command:

       mongod


### 5. Text editor or IDE
All you need for this tutorial is a good text editor or your favourite IDE for web development. 
Our favourite IDEs are IntelliJ or WebStorm. 
If you are not using/having one of those then we recommend following text editor: [Atom](https://atom.io/)

Now you're ready to follow along with this tutorial.

**Welcome!**