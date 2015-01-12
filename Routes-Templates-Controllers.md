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

     $ npm install
     $ bower install

As a result you will now see 2 new folders under your Exercise2: node_modules and bower_components
Now you are ready to start the ember application:

          ember server

### 3. Generate route for URL _/posts_
Our main URL will be _/posts_ so let's generate a route to map the URL with. Issue following command:
 
         ember g route posts

Now we need to bind the _posts_ route with the _post_ model. Change _app/routes/posts.js_ by adding following:

        model: function() {
          return this.store.find('post');
        }

Every _route_ by convention should be backed by a corresponding template. When ember-cli generated _posts_ route it automatically generated a template for that as well. So let's just adjust the contents of the precreated _app/templates/posts.hbs_ so that it lists all posts:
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
          {{#link-to 'posts.post' post}}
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

Finally let's our changes in the browser and make sure that all post.titles are listed on the url _http://localhost:4200/posts_.


### 3. Generate route for URL _/posts/post_
Another URL that we need is going to be _/posts/:id_ so let's generate a route to map the URL with. Issue following command:

         ember g route posts/post

Now we need to bind the _posts/post_ route with the _post_ model _by id_. Change _app/routes/posts/post.js_ by adding following:

        model: function(params) {
          return this.store.find('post', params.post_id);
        }


So let's just adjust the contents of the precreated _app/templates/posts/post.hbs_ so that it displays details of a post. Edit _app/templates/posts/post.hbs_:
```
<div>
    <h1>{{title}}</h1>
</div>

<div>
  {{body}}
</div>

{{outlet}}
```

Now we need to edit _app/templates/posts.hbs_ so that every post.title becomes a link to the post-detail URL:

             <h4>
               {{#link-to 'posts.post' post}}
               {{post.title}} {{/link-to}} <p></p>
            </h4>

Before we can test the new route we need to edit the application router (app/router.js) so that the defined route mapping for posts.post will match following URL requests _http//localhost:4200/posts/1_:

        this.route('posts.post', { path: '/posts/:post_id'});

Finally, we are ready to test the change in the browser!
