## Exercise 4 - The Goal
In this exercise you will become familiar with following parts of Ember: 
 1. Handlebars helpers - by creating a date-time -and a markdown helper
 2. Unittests - by adding unittests for date-time -and markdown helpers
 3. Components - by creating a login component
 4. Computed properties
 5. Services - by creating a session service to contain the current user of the blogg-app

In other words we have a lot to do so let's get started right away.

**Proceed by following the steps below.**

### 1. Get the **code** from Github
By downloading the code from our Github repository you will get all the exercises. In this part of the tutorial we will be working on **Exercise4**

You can get the code either by running _git clone ..._ OR by downloading the ZIP.

Github URL is: [cadec-2015-ember](https://github.com/callistaenterprise/cadec-2015-ember)

### 2. Install Node and Bower dependencies
Before continuing with the exercise you must get all the needed dependencies for our new Ember app. 
Assuming that npm proxy settings are properly configured, you should be able to issue following commands with success:
     
       cd exercise4
       npm install
       bower install

As a result you will now see 2 new folders under your Exercise4: node_modules and bower_components
Now you are ready to start the ember application:

          ember server

### 3. Date-time helper
#### 3.1 Display _comment_ date property
It would be good to display the time of a comment, so first up lets add the date attribute to the comments view.
Open _exercise4/app/templates/posts/post/comments.hbs_ and add the following :

`<br>(<small><em>{{comment.date}}</em></small>)`

after the `{{comment.body}}` and before the end `</li>`, so the file should now look like:

```
<div class="page-header">
  <h1>Comments</h1>
</div>
<ul class='comments'>
  {{#each comment in model}}
    <li class="alert alert-info">{{comment.body}}<br>(<small><em>{{comment.date}}</em></small>)</li>
  {{/each}}
</ul>
<hr>
{{#if isCommenting}}
  <form>
    <div class="form-group">
      <label for="commentText">Comment :</label>
      {{textarea value=commentText cols="50" rows="6" class="form-control" id="commentText"}}
    </div>
    <button {{action "post" this}} class="btn btn-default">Post</button>
  </form>
{{else}}
  <button {{action "addComment" this}} class="btn btn-default">Add Comment</button>
{{/if}}
{{outlet}}
```

As you can see the date is kind of unformatted and slightly long for human consumption.
[[images/Exercise4_Unformatted_date.png]]

#### 3.2 Create _date_time_ helper
Let's create a date-time helper so we can have the opportunity to use [momentjs](http://momentjs.com/) formatting.

We're going to use _ember-cli_ to generate a date-time helper. Go to the command line and issue following commands:
```
cd exercise4
ember g helper DateTime
```

You should see the below, notice how ember uses "-" for camel case delimitation :
```
installing
  create app/helpers/date-time.js
installing
  create tests/unit/helpers/date-time-test.js
``` 

Open _exercise4/app/helpers/date-time.js_ and paste the following into it:
```
import Ember from 'ember';
/* global moment */

export function dateTime(date, format) {
  if (!date) {
    return "";
  }
  if(!format || !(typeof format === 'string' || format instanceof String)){
    return moment(date).format('YYYY-MM-DD');
  } else if(format === 'fromTo'){
    return moment(date).fromNow();
  } else {
    return moment(date).format(format);
  }
  return date;
}

export default Ember.Handlebars.makeBoundHelper(dateTime);

```

You can see that we're using [momentjs](http://momentjs.com/) to format the date and time.  Momentjs is being imported from the global namespace :
`/* global moment */`
becuase it's a none ES6 library.  
The dependency has already been setup but if you like you can take a look at _exercise4/package.json_ and _exercise4/bower.json_ to see how it's being included.

#### 3.2 Add unit-test for _date_time_ helper

Before we use the _date-time_ helper let's create a test to verify it's functionality. 

Open _exercise4/tests/unit/helpers/date-time-test.js_

You can see that the default behaviour of the helper is to return a date with following format _YYYY-MM-DD_. Let's test this with the following code:

```
import {
  dateTime
} from 'exercise4/helpers/date-time';

module('DateTimeHelper');

// Replace this with your real tests.
test('it works', function() {
  var d = new Date('2015-01-05T11:51:00');
  var result = dateTime(d);
  equal(result, '2015-01-05');
});
```

Now go to the command line(make sure you are in _exercise4_ folder) and issue following command:
```
ember test

```

As the result you should see that the _date-time_ test passed!
Try changing the date string in the constructor of Date to get the test to fail.

#### 3.3 Use _date_time_ helper for date formatting
Now we are ready to add the _date-time_ helper to our comments template, and this time we'll use the _fromNow_ format. Open _exercise4/app/templates/posts/post/comments.hbs_

and replace the `{{comment.date}}` mustache with that of the _date-time_ helper :

```
(<small><em>{{date-time comment.date "fromTo"}}</em></small>)
````

Go to your browser and add a comment for a post, the date string will now reflect the time since the post was added :
(a few seconds ago)
[[images/Exercise4_DateFormat_helper.png]]

### 4. _Markdown_ helper
We're now going to create a _markdown_ helper which will apply markdown to the formatting of a blogg post.

#### 4.1 Create _MarkdownFormatter_ helper
Let's create a MarkdownFormatter helper.
Go to the terminal(make sure your in exercise4) and issue following command:
`ember g helper MarkdownFormatter`

Once again the necessary dependencies have already been setup.
Open your new helper _exercise4/app/helpers/markdown-formatter.js_ and amend it as follows:

```
import Ember from 'ember';
/* global Showdown */
export function markdownFormatter(input) {
  var showdown = new Showdown.converter();
  return new Ember.Handlebars.SafeString(showdown.makeHtml(input));
}

export default Ember.Handlebars.makeBoundHelper(markdownFormatter);

```

#### 4.2 Add unit-test for _MarkdownFormatter_ helper
Let's edit the test to make sure it's going to actually do some formatting.
Open _exercise4/tests/unit/helpers/markdown-formatter-test.js_ and amend as follows:

```
import {
  markdownFormatter
  } from 'exercise4/helpers/markdown-formatter';

module('MarkdownFormatterHelper');

// Replace this with your real tests.
test('it works', function() {
  var result = markdownFormatter("###Heading");
  equal(result.string, '<h3 id="heading">Heading</h3>');
  ok(result);
});

```
Go to the command line and run the tests:
´ember test´

The test should pass verification of which is seen by :

`ok 38 PhantomJS 1.9 - MarkdownFormatterHelper: it works``

#### 4.3 Use _MarkdownFormatter_ helper
Lets now edit our _post_ template to use the markdown formatter. Open _exercise4/app/templates/posts/post.hbs_

and replace the `{{body}}` property with :
`{{markdown-formatter body}`

Now go to the browser and edit or add a new blog post applying some markdown formatting e.g. 

[[images/Exercise4_Markdown_helper.png]]

After clicking done you should see the markdown formatted blogg post ... wow! ...
The other cool thing is that because of double bindings you can immediately see the formatted blog appear below.

We hope this section gives you a brief encounter of helpers and their power to help organise complex code that can be re-usable in a simple testable fashion.

### 5. Components
Throughout the exercises you'v probably noticed that there's a _user_ model which is connected to both the _post_ and_comment_ model.  
In this stage we're going to create a _LoginComponent_ which will encapsulate a simple login template with it's backing component.

#### 5.1 Create _comp-login_ component
Create the component(make sure you ar in exercise4) by issuing following command:
`ember g component comp-login`

you should see that the following have been created :

```
installing
  create app/components/comp-login.js
  create app/templates/components/comp-login.hbs
installing
  create tests/unit/components/comp-login-test.js
```

##### 5.1.1 Edit Login components template

We will  add some basic html to our template for the component. 
Open _exercise4/app/templates/components/comp-login.hbs_ and amend as follows:
```
<h2>Login</h2>
<hr>
<form>
  <div class="form-group">
    <label for="username">User name</label>
    {{input value=model.username type='text' class="form-control" id="login-username" placeholder="username"}}
  </div>
  <button {{action "login" this}} class="btn btn-default">Login</button>
</form>
<hr>
```

You can see that we have an action binding on the login button and a binding for the username on login text box.

We need to create a Value Object to hold the model data of this component, it's a transient View model that we'll use to for the views state.

Create a new file _login-vo.js_ in following folder: _excerise4/app/models/_
Edit _excerise4/app/models/login-vo.js_ as follows:
```
import Ember from 'ember';

export default Ember.Object.extend({
  username : ''
});
```
The model basically contains one property, which is _username_.  
You might think it's a bit of an overkill to create a model for one property but this illustrates separation.

##### 5.1.2 Edit login components js file 

The component file is an ###almgamation of a View and a Controller##. It contins actions and properties just like a controller.
Let's open it up and add some code to match the component's template.

Open the component file _exercise4/app/components/comp-login.js_ and amend as follows:
```
import Ember from 'ember';
import LoginVo from 'exercise4/models/login-vo';

export default Ember.Component.extend({

  // params
  store : {},

  // properties
  userFound : true,
  model : {},

  // events
  success : 'loginSuccess',

  failure : 'loginFailure',

  initVo : function(){
    this.set('model', LoginVo.create({}));
  }.on("init"),

  actions :{
    login: function(){
      var self = this;
      var loginModel = this.get('model');
      var userName = loginModel.get('username');
      // find user based on user name
      this.store.find('user', {username : userName}).then(
        function(users){
          if(users && users.get('length') == 1){
            self.set('userFound', true);
            self.sendAction('success', users.objectAt(0));
          } else {
            self.set('userFound', false);
            self.sendAction('failure', userName);
          }
        });
    }
  }
});

```

You'll notice that the store is now a property, and will be passed in from the controller.
The reason for this is that the component should be self contained and doesn't have a direct hook into the application resources.

We're importing the `login-vo` model using an ES6 `import` and then initialise it by listening to the init event of the component.
Next is the login action, which retrieves the `username` from the `login-vo` and fires off a find on the user model.

#### 5.2  Use login component
We now need to create a _login_ and _logoff_ routes with corresponding templates so that we can use our _login_ component created in the previous step. The component needs to be added to the login template and will send events to it's enclosing controller which in our case will be the LoginController.

Let's create the routes and the controller(make sure that you are in exercise4) by issuing following commands:
```
ember g route login
ember g route logoff
ember g controller login

```

Open _exercise4/app/templates/login.hbs_ and paste over the file (remove the outlet):
```
{{comp-login store=store}}
```
Now it's time for us to see it in action! 
Open your browser and go to _http://localhost:4200/login_

You should now see the login page.

[[images/Exercise4_Login_route_form.png]]

#### 5.3 Listen to events fired by login component
We need to set up actions that listen to the components default events:
* loginSuccess
* loginFailure
Because we are using the component on the URL _/login_ the appropriate controller for these actions is _LoginController_.
Open _exercise4/app/controllers/login.js_ and edit it as follows:
```
import Ember from 'ember';

export default Ember.Controller.extend({
  actions :{
    // the below actions are sent by the login component
    loginSuccess : function(user){
      console.debug('loginSuccess : ' + user.get('username'));
    },
    loginFailure : function(username){
      console.debug('loginFailure : ' + username);
    }
  }
});
```

Now go to the browser visit following URL _http://localhost:4200/login_.

If you enter one of the known users(stephen,jonas or sedina) you should see that we get a _loginSuccess_ message in the browser console.

Try with something else and you should get _loginFailure_.

We now have the component communicating back to the controller.
Let's update the login controller to redirect to route _posts_ if we get a _loginSuccess_.
Open _exercise4/app/controllers/login.js_ and edit it as follows:

```
import Ember from 'ember';

export default Ember.Controller.extend({
  actions :{
    // the below actions are sent by the login component
    loginSuccess : function(user){
      console.debug('loginSuccess : ' + user.get('username'));
      this.transitionToRoute('posts');
    },
    loginFailure : function(username){
      console.debug('loginFailure : ' + username);
    }
  }
});

```
Finally we are ready to test in the browser.  
Visit URL _http://localhost:4200/login_ and login as one of the existing users: stephen, jonas or sedina.
Clicking on the _Login_ button should redirect you to the _/posts_ URL.

#### 6. Services
We need a way of saving the current user for the applications client session.  This will enable us to attach a user to a post or comment plus show who's logged into the system.

##### 6.1 Create SessionService
Go to the terminal and issue the following command:
`ember g service session`

As the result you should see the following :
```
installing
  create app/initializers/session-service.js
  create app/services/session.js
installing
  create tests/unit/services/session-test.js
```

Now we have a SessionService which we can use to place the current user. 

Open _exercise4/app/services/session.js_ and edit it as follows:

```
import Ember from 'ember';

export default Ember.Object.extend({
  currentUser : null,
  username : function(){
    var currentUser = this.get('currentUser');
    if(currentUser){
      return currentUser.get('username');
    } else {
      return 'no current user, please login!';
    }
  }.property('currentUser'),
  isLoggedIn : function(){
    var currentUser = this.get('currentUser');
    if(currentUser){
      return true;
    } else {
      return false;
    }
  }.property('currentUser')
});

```

We're basically creating a placeholder for the currentUser, plus computed properties for the username based on the currentUser and a computed property to check if the user isLoggedIn i.e. the currentUser isn't null.

##### 6.1.1 Reveal SessionService for controllers and routes
Now then, what we want is for this session to be present in all controllers and routes of which we're going to use the session-initialiser to achieve this.

Open _exercise4/app/initializers/session-service.js_ and edit it as follows:
```
export function initialize(container, application) {
  application.inject('route', 'session', 'service:session');
  application.inject('controller', 'session', 'service:session');
}

export default {
  name: 'session',
    initialize: initialize
};

```

We're just amending the controller injection.
We now have access to the current user in the session service and its property currentUser.

##### 6.2 Use SessionService
Let's use the service from the _login_ controller.

Open _exercise4/app/controllers/login.js_ and edit it as follows::

```
import Ember from 'ember';

export default Ember.Controller.extend({
  actions :{
    // the below actions are sent by the login component
    loginSuccess : function(user){
      console.debug('loginSuccess : ' + user.get('username'));
      // if found then add that user to the session
	  // after injection the session will show up as a property.
      this.session.set('currentUser', user);
      this.transitionToRoute('posts');
    },
    loginFailure : function(username){
      console.debug('loginFailure : ' + username);
	  this.session.set('currentUser', null);
    }
  }
});
```
##### 6.2.1 Use SessionService from header template
We want to display the current user in the header template, so for that we will use SessionService.

Open _exercise4/app/templates/p-header.hbs_  and paste:
```
<!-- Fixed navbar -->
<div class="navbar navbar-default navbar-fixed-top" role="navigation">
  <div class="container">
    <div class="navbar-header">
      <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      </button>
      <a class="navbar-brand" href="#">Cadec Blog</a>
    </div>
    <div class="collapse navbar-collapse">
      <ul class="nav navbar-nav">
        <li>{{#link-to 'posts'}}Posts{{/link-to}}</li>
      </ul>
      <ul class="nav navbar-nav navbar-right">
        {{#if session.isLoggedIn}}
          <li><p class="navbar-text"> Signed in as {{session.username}} </p></li>
          <li>{{#link-to 'logoff'}}<i class="fa fa-power-off"></i> Log off{{/link-to}}</li>
        {{else}}
          <li><p class="navbar-text">{{session.username}}</p></li>
          <li>{{#link-to 'login'}}<i class="fa fa-power-on"></i> Log In{{/link-to}}</li>
        {{/if}}

      </ul>
    </div>
    <!--/.nav-collapse -->
  </div>
</div>

```

You can see how the session properties are being exposed by bindings to the header template: 
* {{session.username}}
* {{#if session.isLoggedIn}}

This is primarily a demonstration of computed properties which get re-calculated every time its observing property changes, in our case _currentUser_.

##### 6.2.2 Use SessionService from logoff route
When you click logoff you will be redirected to a blank page. 
Let's add some logic to the logoff route to annul the session and redirect to the _/login_ instead.

Open _exercise4/app/routes/logoff.js_ and paste the following :
```
import Ember from 'ember';

export default Ember.Route.extend({
  beforeModel: function() {
    this.session.set('currentUser', null);
    this.transitionTo('login');
  }
});

```
Test by browsing to _http://localhost:4200/login_, use one following users(sedina, jonas, stephen).

[[images/Exercise4_Session_service.png]]

Summary so far :
* date-time helper
* markdown helper
* login - demonstrates a component
* session service - demonstrates a session wide service that contains the current user.

The final stage is to the currentUser to a new post and comment.

Observe!!! here we should add the step how to protect all resources with the application controller
so that not-signed in visitor may not see the posts or similar

#### Ammend currentUser to post and comment
Open :
exercise4/app/routes/posts/new.js

paste the following :
import Ember from 'ember';

export default Ember.Route.extend({
  model: function() {
    return this.store.createRecord('post', {
      title : '',
      body: '',
      user : this.session.get('currentUser')
    });
  }
});

and also for a comment :
Open :
exercise4/app/controllers/posts/post/comments.js

paste the following :

```
import Ember from 'ember';

export default Ember.ArrayController.extend({
  // retrieve the post model
  needs: "posts/post",
  postModel: Ember.computed.alias("controllers.posts/post.model"),

  // controlls the visibility of the comments text area
  isCommenting : false,

  commentText : '',
  actions : {
    post : function(){
      var self = this;
      var postModel = this.get('postModel');
      var now = new Date();
      var comment = self.store.createRecord('comment', {
        body : self.get('commentText'),
        date: now,
        post: postModel,
        user: this.session.get('currentUser')
      });


      comment.save().then(function(){
        postModel.get('comments').then(function(comments){
          comments.addObject(comment);
          postModel.save().then(
            function(){
              self.set('commentText', '');
              self.set('isCommenting', false);
            },
            function (error) {
              console.log("API error occured - " + error.responseText);
              alert("An error occured - REST API not available - Please try again");
            });
        });
      }, function(err) {
        console.log(err);
      });

    },
    addComment : function(){
      this.set('isCommenting', true);
    }
  }
});

```

in both cases we're adding the session.currentUser to the post and comments model.


Now we need to see the user for the comment
Open :
exercise4/app/templates/posts/post/comments.hbs

paste :
```
<div class="page-header">
  <h1>Comments</h1>
</div>
<ul class='comments'>
  {{#each comment in model}}
    <li class="alert alert-info"><small><em>{{comment.user.username}} says :</em></small><br>
      {{comment.body}}<br>
      (<small><em>{{date-time comment.date "fromTo"}}</em></small>)</li>
  {{/each}}
</ul>
<hr>
{{#if isCommenting}}
  <form>
    <div class="form-group">
      <label for="commentText">Comment :</label>
      {{textarea value=commentText cols="50" rows="6" class="form-control" id="commentText"}}
    </div>
    <button {{action "post" this}} class="btn btn-default">Post</button>
  </form>
{{else}}
  <button {{action "addComment" this}} class="btn btn-default">Add Comment</button>
{{/if}}
{{outlet}}

```


At this point we now have a user connected to a post or comment once logged in.
There's still lots more to do, namely redirecting if not logged in, a user crud etc ..
Please feel free to spend some time going through this exercises material and continue with the application.