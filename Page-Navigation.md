## Exercise 3 - The Goal
In this exercise you will become more familiar with routing, controllers (and their actions) partial templates and finally the RestAdapter for communicating to the rest api by removing the fixture adapter.
It includes the following steps :+1: 

1. Getting the code
2. Installing npm and bower
3. New post route
4. Model override in the posts/new route
5. New post Controller
 1. New post actions
6. Add Comments
 1. Comments controller
 2. Comments actions
7. Edit posts
 1. Partial edit template
8. Switching to the Rest adapter

### 1. Get the **code** from Github
By downloading the code from our Github repository you will get all the exercises. In this part of the tutorial we will be working on **Exercise3**

You can get the code either by running _git clone ..._ OR by downloading the ZIP.

Github URL is: [cadec-2015-ember](https://github.com/callistaenterprise/cadec-2015-ember)

### 2. Install Node and Bower dependencies
Before continuing with the exercise you must get all the needed dependencies for our new Ember app. 
Assuming that npm proxy settings are properly configured, you should be able to issue following commands with success:
     
     $ cd exercise3
     $ npm install
     $ bower install

As a result you will now see 2 new folders under your Exercise3: node_modules and bower_components
Now you are ready to start the ember application:

          ember server

### 3. New post route for URL _/posts/new_

go into the exercise3 dir :
`cd exercise3/`

create the new route

`ember g route posts/new`

this will create a route, a template and a test :
```
installing
  create app/routes/posts/new.js
  create app/templates/posts/new.hbs
installing
  create tests/unit/routes/posts/new-test.js
```

open the main router :
`exercise3/app/router.js`

you should see that a new sub route has been ammended to the routing map :

```
import Ember from 'ember';
import config from './config/environment';

var Router = Ember.Router.extend({
  location: config.locationType
});

Router.map( function() {
  this.resource("posts", function() {
    this.resource("posts.post", {
      path: ":post_id"
    }, function() {
      this.route("comments");
    });
    // the new subroute
    this.route("new");
  });
});

export default Router;
```

##### Add a new heading to the new template :
open :
exercise3/app/templates/posts/new.hbs

Paste the following :
```
<h2>New Post</h2>
{{outlet}}
```


Lets create a button that will link us to the new page
open :
`exercise3/app/templates/posts.hbs`

paste the following into posts.hbs :
```
<div>
  <h1>Posts</h1>
  <hr>
</div>
<div class="row">

  <div class="col-md-3">
    {{link-to 'New Post' 'posts.new' class="btn btn-default btn-lg"}}
    {{#each post in model}}
      <div>
        <h4>
          {{#link-to 'posts.post.comments' post}}
            {{post.title}} {{/link-to}}
          <p></p>
        </h4>
        <hr>
      </div>
    {{/each}}
  </div>
  	
  <div class="col-sm-8 col-sm-offset-1">
    {{outlet}}
  </div>

</div>
```

If your server is not running then cd into the exercise3 folder and type the following :

`ember server`

then 
navigate to the below in your browser :
http://localhost:4200/posts

you should now see the 'New Post' button

When you click the 'New Post' button you should be redirected to the posts/new route.
We have now created a subroute to the posts resource ( route ).  Remember that a resource is a route that can contain nested routes/resources.
Its time to create a new post form and bind it to a newly created post model.


### 4. Model override in the posts/new route

A controller always gets it's model from the router by overriding the routes model function or setting it directly by overriding the routes setUpController function.
In our case we're going to override the Routes model function and return a newly created post model.

open the new.js route :
`exercise3/app/routes/posts/new.js`

Paste the following into the file :
```
import Ember from 'ember';

export default Ember.Route.extend({
  model: function() {
    return this.store.createRecord('post');
  }
});
```

Then open :

`exercise3/app/templates/posts/new.hbs`

and paste the following :

```
<form>
  <div class="form-group">
    <label for="title">Title</label>
    {{input type='text' value=title class="form-control" id="title" placeholder='Enter Title'}}
  </div>
  <div class="form-group">
    <label for="body">Body</label>
    {{textarea value=body cols="50" rows="6" class="form-control" id="body" placeholder='Enter Body'}}
  </div>

  <button {{action "done" this}} class="btn btn-default">Done</button><button {{action "cancel" this}} class="btn btn-default">Cancel</button>
</form>
```

What we're doing here is setting up double bindings between the new post model returned by the route into the input and text are helper by setting the respective value properties.

Once this is done make sure your running ember server ( exercise3 dir, ember server) and navigate to the app url :
http://localhost:4200/posts

Then click on the New Post button, you should now see a simple new post form.

If you type a title you should see it showing up in the posts list, this is the double binding at work.

We have a problem, in that if you click on the done or cancel button nothing happens or more like you'll get an error in the consul :
Nothing handled the action 'done'

### 5. New post Controller 

Lets go and create some actions in the posts/new.js controller to handle these actions.
First we'll need to create a new controller, note that ember is automagically creating a controller, if we want anymore some usable functionality we need to create our own but following the conventions.
As we have a route of posts/new we need to create a controller that reflects this naming standard, so open your terminal, make sure your in the exercise3 dir and type :
ember g controller posts/new

you should see the following output :
```
installing
  create app/controllers/posts/new.js
installing
  create tests/unit/controllers/posts/new-test.js
```

Then go open the new controller :
`app/controllers/posts/new.js`

and paste the following :
```
import Ember from 'ember';

// needs to be an ObjectController because we're working on 1 object!!
export default Ember.ObjectController.extend({
  actions: {
    done: function() {
      var self = this;
      this.get('model').save().then(function(post){
        self.transitionToRoute('posts.post.comments', post.get('id'));
      }, function(err) {
        console.log(err);
      });
    },
    cancel : function(post){
      post.destroyRecord();
      this.transitionToRoute('posts');
    }
  }
});
```

#### 5.1 New post actions

Go back to the browser, click the 'New Post' button write a post and click done ...
Your post should now show up in your list and be saved by ember-data.
Try this again and press cancel, you should see that the new post model has been destroyed.
   
#### The done action :
here we retrieve the current model ( new posts model ) and save it, simple ... although you'll notice we're dealing with a deferred hence the .then closure.  When saving a record we would normally do a post/put to the server as a result we need to defer further execution.  so in our case we don't transition until the post has been completed.

#### The cancel action :
With the destroyRecord we can move on immediately and let the destroy happen in the background.

At this point you'll probably thinking about the comments that we're redirected to.

### 6. Add comments

#### 6.1. Comments controller
Lets go ahead and create the add comments button and a comments controller.  We've already created the route in the previous exercise so just continue with the following :

`ember g controller posts/post/comments`

open: controllers/posts/post/comments

Change controller type to ArrayController ( it contains an array of comments !)

```
export default Ember.ArrayController.extend({
```

open: 
`routes/posts/post/comments.js`
paste the following over the file :

```
import Ember from 'ember';

export default Ember.Route.extend({
  model: function() {
    var postModel = this.modelFor('posts.post');
    return postModel.get('comments');
  }
});
```

This will prepare the model(s) for the comments controller

Ammend the comments hbs template with an add button :
open :
`app/templates/posts/post/comments.hbs`

and paste the following :

```
<div class="page-header">
  <h1>Comments</h1>
</div>
<ul class='comments'>
  {{#each comment in model}}
    <li class="alert alert-info">{{comment.body}}</li>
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

#### 6.2. Comments Action

if you go back to your browser you'll notice that the add comment button will appear.
We need to cover the action of that button

enter the following command :
`ember g controller posts/post/comments`

open :
`exercise3/app/controllers/posts/post/comments.js`

and copy the following over the file :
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
        post: postModel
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

Some explaing is required as to how the properties on the comments.hbs template relate back to the comments.js controller.

### 7. Edit posts

To edit posts we first need an edit button.
open:
`exercise3/app/templates/posts/post.hbs`

paste the following :
```
{{#if isEditing}}
  {{partial "posts/p-edit"}}
{{else}}
  <button {{action "edit" this}} class="btn btn-default">Edit</button>
{{/if}}
<h3>{{title}}</h3>
<p>{{body}}</p>
<hr>
{{outlet}}
```

Now add an action to the posts/post controller, so first create the post controller :

open :
`exercise3/app/controllers/posts/post.js`

and paste the following :

```
import Ember from 'ember';

export default Ember.ObjectController.extend({
  isEditing : false,
  actions : {
    edit : function(){
      this.set('isEditing', true);
    },
    done : function(post){
      this.set('isEditing', false);
      post.save();
    },
    cancel : function(post){
      post.rollback();
      this.set('isEditing', false);
      this.transitionToRoute('posts.post.comments', post.get('id'));
    }
  }
});
```

### 7. Partial edit template

This will cover the actions of the edit button, although if you closely look at the post.hbs template you'll notice :
```
{{#if isEditing}}
  {{partial "posts/p-edit"}}
{{else}}
```

We'll create a partial template that includes the post form, which we can share between the new post and edit post.
enter the following :
`ember g template posts/p-edit`

open :
`exercise3/app/templates/posts/p-edit.hbs`

and paste the following :
```
<form>
  <div class="form-group">
    <label for="title">Title</label> with de
    {{input type='text' value=title class="form-control" id="title" placeholder='Enter Title'}}
  </div>
  <div class="form-group">
    <label for="body">Body</label>
    {{textarea value=body cols="50" rows="6" class="form-control" id="body" placeholder='Enter Body'}}
  </div>

  <button {{action "done" this}} class="btn btn-default">Done</button><button {{action "cancel" this}} class="btn btn-default">Cancel</button>
</form>
```

Add the p-edit.hbs partial to the posts/new.hbs.
open :
`exercise3/app/templates/posts/new.hbs`

paste the following over the file :
```
<h2>New Post</h2>
<hr>
{{partial "posts/p-edit"}}

{{outlet}}
```

notice that we're replacing the form with the partial

At this point we now have a fully editable blog with comments.
We have one problem though, in that when we refresh the page our edits vanish ...
It's time to talk to the backend.  This is done by changing the application adapter to a rest adapter.

### 8. Switching to the RestAdapter

open :
`exercise3/app/adapters/application.js`

and paste the following over the file :
```
import DS from 'ember-data';

export default DS.RESTAdapter.extend({
    namespace: 'api'
});
```

Going back to the browser the data may have vanished.. in which case we need to reset the database.
Navigate to :
`http://localhost:4200/api/data/reset`

This will reset the mongodb default data.

Go back to :
`http://localhost:4200/posts/`

and you should see the default data.
Try adding a post and then refreshing after clicking the done button.
The post should have been persisted ..