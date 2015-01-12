## Exercise 3 - The Goal
In this exercise you will become more familiar with routing and templating in Ember.js.
_TODO_

### 1. Get the **code** from Github
By downloading the code from our Github repository you will get all the exercises. In this part of the tutorial we will be working on **Exercise3**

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

### 3. Generate route for URL _/posts/new_
To be able to add a new blogpost we need a new URL  _/posts/new_ so let's generate a route to map the URL with. Issue following command:

       ember g route posts/new


1. get code if not done in prev. step
2. run npm install and bower install
3. make sure to run exercise3/ember server
4. Create _new_ route for blogposts

        ember g route posts/new


5. Edit newly created app/routes/posts/new.js and specify _post_ model that will return a new record

         model: function() {
            return this.store.createRecord('post');
         }


6. Edit the application router(app/router.js) so that it groups the _new_ route under _/posts_. The mapping should now look as follows:


        Router.map(function() {
           this.resource('posts', { path: '/posts' }, function() {
             this.route('new');
           });

           this.route('posts.post', { path: '/posts/:post_id'});
        });

7. Add a "New Post"-button to posts.hbs template (should be placed under the list of post.titles):

            <div>{{#link-to 'BlogPosts.new' class='btn btn-primary btn-lg active' role='button'}}New Post{{/link-to}}</div>

8. Test and verify that the "New Post" button is visible and that make sure that you don't get any errors in the app log

![](https://cloud.githubusercontent.com/assets/2729161/5678288/0df3ffc6-97f1-11e4-8e73-663d92b58d27.png)

9. edit the new template app/routes/posts/new.hbs so that it will represent as a modal dialog for new blog post



             <div class="modal-dialog" id="new-post">
             <div class="modal-content">
             <div class="modal-header">
                <button type="button" class="close" aria-hidden="true" {{action 'cancel' content}}>&times;      </button>
                <h4 class="modal-title">New Post</h4>
             </div>
             <div class="modal-body">
              <div class="form-group">
                <label for='title'>Title</label>
                {{input elementId='title' valueBinding='content.title' placeholder='Enter Title' class='form-control'}}
               </div>

               <div class="form-group">
                <label for='body'>Body</label>
                {{textarea elementId='body' valueBinding='content.body' placeholder='Enter Body' rows='3' class='form-control'}}
              </div>
             </div>
            <div class="modal-footer">
             <button type="submit" class="btn btn-default" {{action 'save' content}}>Save</button>
              <button type="button" class="btn btn-primary" {{action 'cancel' content}}>Cancel</button>
            </div>
          </div><!-- /.modal-content -->
        </div><!-- /.modal-dialog -->

       

10. Create a controller for the new  posts route:

         ember g controller posts/new

This command will generate a controller that will end up under app/controllers/posts

11. Edit the new.js controller by adding action methods that will be called from the modal dialog. We need to add actions for _save_ and _cancel_ buttons:

          actions: {
            save: function() {
              var self = this;
              this.get('model').save().then(function(post) {
                 self.transitionToRoute('posts.index');
              }, function(post) {
                 console.log('Error saving post: ' + post.get('title'));
                 self.transitionToRoute('posts');
              });
            },
            cancel: function() {
               this.get('model').deleteRecord();
               this.transitionToRoute('posts');
            }
         }


12. Test your changes in the browser and verify that you are able to create a new blogpost. 

![](https://cloud.githubusercontent.com/assets/2729161/5665719/9cb8f5f0-975a-11e4-9999-75c7be3d7b22.png)

