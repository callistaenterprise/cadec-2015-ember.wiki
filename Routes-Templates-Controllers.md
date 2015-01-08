exercise route generator and show the connection between route-controllers

Router and routes 

Routes vs resources

custom URLs and routes

Step-by-step notes:

1. get code if not done in prev. step
2. run npm install and bower install
3. make sure to run exercise2/ember server
4. ember g route posts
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
8. test and make sure that all post.titles are listed
9. ember g route posts/post (add post route to show post body and later comments)
10. edit templates/posts/post.hbs

        <h3>{{title}}</h3>
        <p>{{markdown-formatter body}}</p>


