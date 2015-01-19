The application that we will be building during this and next coming exercises is a "BlogPost". 
Let's get started!

## Exercise 1 - The Goal
In this exercise you will become a friend with the big "M" in the MVC pattern, in other words you will exercise _Ember data_ Models with "fixtures". You will create the domain model for our new BlogPost app.
After completing this exercise you will have a basic understanding of EmberData and it's Models.

### 1. Get the **code** from Github
By downloading the code from our Github repository you will get all the exercises. In this part of the tutorial we will be working on **Exercise1**

You can get the code either by running _git clone ..._ OR by downloading the ZIP.

Github URL is: [cadec-2015-ember](https://github.com/callistaenterprise/cadec-2015-ember)

### 2. Install Node and Bower dependencies
Before continuing with the exercise you must get all the needed dependencies for our new Ember app. 
Assuming that npm proxy settings are properly configured, you should be able to issue following commands with success:

     $ npm install
     $ bower install

As a result you will now see 2 new folders under your Exercise1: node_modules and bower_components


### 2. Create _post_ model with **ember-cli**
EmberData is a library that manages finding models, making changes, and saving them back to the server.

A model is a class that defines the properties and behavior of the data presented to the user. Anything that the user expects to see if they leave your app and come back later (or if they refresh the page) should be represented by a model.

For our BlogPost application we will need to define three models that will be used to describe our Blog-post records.

Open up a command prompt and step into _Exercise1_ directory. You should see following contents
![](https://cloud.githubusercontent.com/assets/2729161/5646489/318b7a88-967d-11e4-8b0c-b220412c1958.png)

To create a model with ember-cli is as simple as issuing following command 

     $ ember g model post

With this command we are simply telling ember-cli that we want to use the predefined generator for model and and that we want to name the new model "post".

ember-cli will automatically create 2 files for us, _exercise1/app/models/post.js_ and _exercise1/tests/unit/models/post-test.js_, with the skeleton code.
**_exercise1/app/models/post.js_** should contain following code:

      import DS from 'ember-data';

      export default DS.Model.extend({
  
      });


### 3. Add properties to _post_ model with "Fixtures"
Edit _exercise1/app/models/post.js_ by adding _title_ and _body_ properties and fixture data

```
import DS from 'ember-data';

var Post = DS.Model.extend({
  title: DS.attr('string'),
  body: DS.attr('string'),
  user: DS.belongsTo('user'),
  comments : DS.hasMany('comment', {async:true})
});

Post.reopenClass({
  FIXTURES : [
    {'id':'1', 'title':'Stephens Blog', 'body':'Ember Rocks!', 'user':'1', 'comments':['1', '2']},
    {'id':'2', 'title':'Jonases Blog', 'body':'A host, of golden daffodils', 'user':'2', 'comments':['3', '4']},
    {'id':'3', 'title':'Sedinas Blog', 'body':'I wandered lonely as a cloud', 'user':'3', 'comments':['5', '6']}
  ]

});


export default Post;

```

### 4. Inspect in Chrome with Ember Inspector
To be able to inspect our BlogPost app, we need to start it. Issue following command in your command prompt:

      $ exercise1/ember server

Navigate to _http://localhost:4200_ an open DeveloperTools-Ember Inspector.
Ensure that in-memory DataStore contains our newly created _post_ model/entity:

![](https://cloud.githubusercontent.com/assets/2729161/5646523/94f8053c-967d-11e4-9fbb-222788166bbb.png)

### 5. Create _comment_ model with ember-cli
This step is very similar to step 2 where we created _post_ model. In this step you will create a new _comment_ model using ember-cli. Use guidelines in step 2 for your help.

### 6. Add properties to _comment_ model with "Fixtures"
Edit _exercise1/app/models/comment.js_ by adding it's properties and fixture data

```
import DS from 'ember-data';


var Comment = DS.Model.extend({
  post: DS.belongsTo('post'),
  user: DS.belongsTo('user'),
  body: DS.attr('string'),
  date: DS.attr('date')
});

Comment.reopenClass({
  FIXTURES: [
    {'id':'1', 'body':'A framework for creating ambitous web applications', 'date':new Date(), 'post':'1', 'user': '3'},
    {'id':'2', 'body':'It really is!', 'date':new Date(), 'post':'1', 'user': '3'},
    {'id':'3', 'body':'Beside the lake, beneath the trees', 'date':new Date(), 'post':'2', 'user': '1'},
    {'id':'4', 'body':'Fluttering and dancing in the breeze', 'date':new Date(), 'post':'2', 'user': '1'},
    {'id':'5', 'body':'That floats on high o er vales and hills', 'date':new Date(), 'post':'3', 'user': '2'},
    {'id':'6', 'body':'Continuous as the stars that shine', 'date':new Date(), 'post':'3', 'user': '2'}
  ]

});

export default Comment;
```

### 7. Create _user_ model with ember-cli
This step is very similar to step 2 and where we created _post_ model. In this step you will create a new _user_ model using ember-cli. Use guidelines in step 2 for your help.

### 8. Add properties to _user_ model with "Fixtures"
Edit _exercise1/app/models/user.js_ by adding it's properties and fixture data

```
import DS from 'ember-data';

var User = DS.Model.extend({
  username: DS.attr('string'),
  email: DS.attr('string'),
  posts: DS.hasMany('post', {async:true}),
  comments: DS.hasMany('comment', {async:true})
});

User.reopenClass({
  FIXTURES: [
    {'id':'1','username' : 'stephen','email':'stephen.white@callistaenterprise.se', 'posts' : ['1'], 'comments' : ['3', '4']},
    {'id':'2','username' : 'sedina','email':'sedina.oruc@callistaenterprise.se', 'posts': ['2'], 'comments' : ['5', '6']},
    {'id':'3','username' : 'jonas','email':'jonas.behmer@callistaenterprise.com', 'posts': ['3'], 'comments' : ['1', '2']}
  ]

});

export default User;
```

### 9. Create a "Fixture" adapter on the application level

Ember-data comes packaged with a RESTAdapter and FixtureAdapter. The FixtureAdapter provides an in memory browser store and is mostly useful for testing and development. 

Let's create a fixture adapter for the entire application(we could do it for specific models as well) using ember-cli, you simply need to issue following command:

      $ ember g adapter application

You will find the newly created adapter under _exercise1/app/adapters/_

Edit _exercise1/app/adapters/application.js_ by changing the type of it to "FixtureAdapter":

     import DS from 'ember-data';

     export default DS.FixtureAdapter.extend({
     });



#### 10. Inspect in Chrome with Ember Inspector
The DeveloperTools-Console allow us to manipulate with the in-memory DataStore. Having in mind that we added a _FixtureAdapter_ for the application in the prev. step, we should now be able to retrieve the fixture data that we have bound to our _post_  and _comment_ models.
You can do it by typing following into your DeveloperTools-Console:

     store = Exercise1.__container__.lookup('store:main');
     allUsers = store.find('user');
     allPosts = store.find('post');
     allComments = store.find('comment');

As the result you should be able to se the fixture data as on the picture below

![](https://cloud.githubusercontent.com/assets/2729161/5678907/c45fd0ae-97f7-11e4-929a-5d5fd1ec3dc2.png)

**Congratulations, now you have deserved a coffee break!!**