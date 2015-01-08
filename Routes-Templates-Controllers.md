exercise route generator and show the connection between route-controllers

Router and routes 

Routes vs resources

custom URLs and routes

Step-by-step notes:

1. get code if not done in prev. step
2. run npm install and bower install
3. make sure to run exercise2/ember server
4. ember g route posts, Explain what is happening inside app/router.js when a new route is added/created
5. edit posts.hbs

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

6. edit route/posts.js

        model: function() {
          return this.store.find('post');
        }
7. test and make sure that all post.titles are listed on the url http://localhost:4200/posts
8. ember g route posts/post (add post route to show post body and later comments)
9. edit templates/posts/post.hbs so that it displays title and body

        <div>
           <h1>{{title}}</h1>
        </div>

        <div>
          {{body}}
        </div>

        {{outlet}}

10. edit routes/posts/post.js

        model: function(params) {
          return this.store.find('post', params.post_id);
        }


11. edit templates/posts.hbs so that every title becomes a link to the post-detail view

             <h4>
               {{#link-to 'posts.post' post}}
               {{post.title}} {{/link-to}} <p></p>
            </h4>

12. Edit application router (app/router.js) so that the defined route mapping for posts.post will match following URL requests _http//localhost:4200/posts/1_:

        this.route('posts.post', { path: '/posts/:post_id'});
