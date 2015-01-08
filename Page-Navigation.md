1. get code if not done in prev. step
2. run npm install and bower install
3. make sure to run exercise3/ember server
4. Run ember g route posts/new to create a new route for blogposts
5. Ensure that the application router(app/router.js) contains a mapping for our newly created route

          this.route('posts/new');

7. Add a "New Post"-button to posts.hbs template (should be placed under the table):

            <div>{{#link-to 'BlogPosts.new' class='btn btn-primary btn-lg active' role='button'}}New Post{{/link-to}}</div>

6. edit the new template app/routes/posts/new.hbs

       