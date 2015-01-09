**Must add event propagation: View-to-Controller-to-Route**
`http://emberjs.com/guides/views/handling-events/`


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


12. Test your changes in the browser and verify that you are able to create a new blogpost. And you are not redirected to another route.

![](https://cloud.githubusercontent.com/assets/2729161/5665719/9cb8f5f0-975a-11e4-9999-75c7be3d7b22.png)


12. Generate a new model for the comments : 
      
         ember g model comment


13. Add properties and fixtures to _Comment_ model, please follow same pattern as we did with app/models/post.js:

           // properties of Comment model
           post: DS.belongsTo('post'),
           body: DS.attr('string')

         //fixtures to be used with the comment model
           FIXTURES: [
             {'id':'1', 'title':'Stephens Blog', 'body':'Ember Rocks!'},
             {'id':'2', 'title':'Jonases Blog', 'body':'A host, of golden daffodils'},
             {'id':'3', 'title':'Sedinas Blog', 'body':'I wandered lonely as a cloud'}
           ]

14. Generate a new adapter for comment model:

        ember g adapter comment

15. Change type of _comment_ adapter to "FixtureAdapter" (use app/adapters/post.js as help).

16. Edit app/templates/posts/post.js so template to list comments

          <hr>

          <div class="page-header">
              <h1>Comments</h1>
          </div>

          <ul class='comments'>
             {{#each comment in comments}}
                <li class="alert alert-info">{{comment.body}}</li>
             {{/each}}
          </ul>

           <hr>


17. Generate a new route and template for the comments: 

         ember g route posts/post/comments

18. Edit application router mappings to group and include _comments_ route under _posts.post_. Your router map should contain following  mappings:

        Router.map(function() {

           this.resource('posts', { path: '/posts' }, function() {
              this.route('new');
           });

           this.resource('posts.post', { path: '/posts/:post_id'}, function(){
             this.route('comments', { path: 'comments/:comment_id' });
           });
        });


18. Edit app/models/post.js so that it includes comments relation (check if ok Fixture)

19. TEST and verify that you can see comments for a post like on the screen shot below

![](https://cloud.githubusercontent.com/assets/2729161/5678663/01a44dbc-97f5-11e4-9fb0-503269944cd4.png)