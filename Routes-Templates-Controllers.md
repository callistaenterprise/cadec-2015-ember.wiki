exercise route generator and show the connection between route-controllers

Router and routes 

Routes vs resources

custom URLs and routes

Step-by-step notes:

1. get code if not done in prev. step
2. run npm install and bower install
3. make sure to run exercise2/ember server
4. ember g route posts, Explain what is happening inside app/router.js when a new route is added/created
5. edit application.hbs


        <h1>Ember.js tutorial blog</h1>
        <p>The official Cadec 2015 blog</p>
        <hr>

        {{outlet}}


6. edit posts.hbs

        {{#each post in model}}
           <div>
             <h4>
                {{post.title}} <p></p>
             </h4>
             <hr>
           </div>
        {{/each}}

7. edit route/posts.js
        model: function() {
          return this.store.find('post');
        }
8. test and make sure that all post.titles are listed on the url http://localhost:4200/posts
9. ember g route posts/post (add post route to show post body and later comments)
10. edit templates/posts/post.hbs

        <h3>{{title}}</h3>
        <p>{{markdown-formatter body}}</p>

11. edit routes/posts/post.js

        model: function(params) {
          return this.store.find('post', params.post_id);
        }


12. edit templates/posts.hbs so that every title becomes a link to the post-detail view

             <h4>
               {{#link-to 'posts.post' post}}
               {{post.title}} {{/link-to}} <p></p>
            </h4>

13.
