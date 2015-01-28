## Exercise 2 - The Goal
In this exercise you will become familiar with routing and templating in Ember.js.
After completing this exercise you will have an understanding how to create a route for a given URL and how to match it with a resource and finally present in the view.

### 1. Get the **code** from Github
By downloading the code from our Github repository you will get all the exercises. In this part of the tutorial we will be working on **Exercise2**

You can get the code either by running _git clone ..._ OR by downloading the ZIP.

Github URL is: [cadec-2015-ember](https://github.com/callistaenterprise/cadec-2015-ember)

### 2. Install Node and Bower dependencies
Before continuing with the exercise you must get all the needed dependencies for our new Ember app. 
Assuming that npm proxy settings are properly configured, you should be able to issue following commands with success:
     
     cd exercise2
     npm install
     bower install

As a result you will now see 2 new folders under your exercise2: node_modules and bower_components
Now you are ready to start the ember application:

      ember server

### 3. Generate resource/route for URL _/posts_
Our main URL will be _/posts_ so let's generate a route to map the URL with. Issue following command and make sure not to overwrite the posts model ( answer N ):
 
         ember g resource posts

Now we need to bind the _posts_ route with the _post_ model. Change _exercise2/app/routes/posts.js_ by adding following within extend({ ... }):

        model: function() {
          return this.store.find('post');
        }

Every _route_ by convention should be backed by a corresponding template. When ember-cli generated _posts_ route it automatically generated a template for that as well. So let's just adjust the contents of the precreated _exercise2/app/templates/posts.hbs_ so that it lists all posts:
```
<div>
  <h1>Posts</h1>
  <hr>
</div>

<div class="row">

  <div class="col-md-3">
    {{#each post in model}}
      <div>
        <h4>
            {{post.title}}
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

Finally let's see our changes in the browser and make sure that all post.titles are listed on the url _http://localhost:4200/posts_.

[[images/Exercise2_Posts_title_list.png]]

### 3. Generate route for URL _/posts/post_
Another URL that we need is going to be _/posts/:id_ so let's generate a route to map the URL with. Issue following command:

        ember g route posts/post --type resource --path :post_id

Make sure that the router has the correct nested name for posts/post route: open exercise2/app/router.js and make sure the resource route has the name **posts.post** not just **post!**.

Now we need to bind the _posts/post_ route with the _post_ model _by id_. Change _exercise2/app/routes/posts/post.js_ by adding following:

        model: function(params) {
          return this.store.find('post', params.post_id);
        }


So let's just adjust the contents of the precreated _exercise2/app/templates/posts/post.hbs_ so that it displays details of a post. Edit _exercise2/app/templates/posts/post.hbs_:
```
<div>
    <h1>{{title}}</h1>
</div>

<div>
  {{body}}
</div>

{{outlet}}
```

Now we need to edit _exercise2/app/templates/posts.hbs_ so that every post.title becomes a link to the post-detail URL:
```
        <h4>
          {{#link-to 'posts.post' post}}
            {{post.title}} {{/link-to}}
          <p></p>
        </h4>
```

At this point we should check that the _exercise2/app/router.js_ has been generetad correctly, so that the defined route mapping for posts.post will match following URL requests _http//localhost:4200/posts/1_ .

Open _exercise2/app/router.js_ you will have to ammend posts to the name of the post resource ( posts.post ): 
```
import Ember from 'ember';
import config from './config/environment';

var Router = Ember.Router.extend({
  location: config.locationType
});

Router.map( function() {
  this.resource("posts", function() {
    // ammend posts to post name so posts.post
    this.resource("posts.post", {
      path: ":post_id"
    }, function() {});
  });
});

export default Router;
```

Finally, we are ready to test the change in the browser!

[[images/Exercise2_Posts_body.png]]

### 3. Generate route for URL _/posts/post/comments_
The third URL that we need is the one for listing the comments of a blogpost. 1Generate a new route and template for the comments URL: 

         ember g route posts/post/comments

Next we need to edit application router mappings to group and include _comments_ route under _posts.post_. Your router map (file _exercise2/app/router.js_) should contain following  mappings:
```
import Ember from 'ember';
import config from './config/environment';

var Router = Ember.Router.extend({
  location: config.locationType
});

Router.map( function() {
  this.resource("posts", function() {
    this.route("new");
    this.resource("posts.post", {
      path: ":post_id"
    }, function() {
      this.route("comments");
    });
  });
});

export default Router;

```

You'll notice that we needed to nest the comments route inside the posts/post.

Now we need to edit the precreated template _exercise2/app/templates/posts/post/comments.hbs_ to list all comments of the current post:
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
{{outlet}}
```
Before we can test we need to change the link of the posts.title so that it will display the comments of the current post. Edit _exercise2/app/templates/posts.hbs_:
```
          {{#link-to 'posts.post.comments' post}}
            {{post.title}} {{/link-to}}
```

And then finally we need to make sure the comments route returns the correct comment models. Edit _exercise2/app/routes/posts/post/comments.js_
```
import Ember from 'ember';

export default Ember.Route.extend({
  model: function() {
    var postModel = this.modelFor('posts.post');
    return postModel.get('comments');
  }
});
```
Test and verify that you can see comments for a post like on the screen shot below

[[images/Exercise2_Posts_body_comments.png]]