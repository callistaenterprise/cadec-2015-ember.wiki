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

5. edit mappings in _app/routes/posts.js_

        model: function() {
          return this.store.find('post');
        }

6. edit _app/templates/posts.hbs_

        <div>
          <h1>Posts</h1>
        </div>

        {{#each post in model}}
           <div>
             <h4>
                {{post.title}} <p></p>
             </h4>
             <hr>
           </div>
        {{/each}}

        {{outlet}}

7. test and make sure that all post.titles are listed on the url http://localhost:4200/posts

8. Generate a _route_ for URL _/posts_:

         ember g route posts/post

9. edit _app/routes/posts/post.js_ to query the DataStore for post by id:

        model: function(params) {
          return this.store.find('post', params.post_id);
        }


9. edit _app/templates/posts/post.hbs_ so that it displays title and body of the blogpost

        <div>
           <h1>{{title}}</h1>
        </div>

        <div>
          {{body}}
        </div>

        {{outlet}}


11. edit _app/templates/posts.hbs_ so that every title becomes a link to the post-detail view

             <h4>
               {{#link-to 'posts.post' post}}
               {{post.title}} {{/link-to}} <p></p>
            </h4>

12. Edit application router (app/router.js) so that the defined route mapping for posts.post will match following URL requests _http//localhost:4200/posts/1_:

        this.route('posts.post', { path: '/posts/:post_id'});
