### April 20

Demo looks OK. Some bugs are still open.

### March 16

Progress on tabbed interface, working on cart.

### Feb 24

Ming did not attend. Says shopping cart is working.

Can draw text on a 3D brickwall, updates dynamically.

For next meeting:

* Get all the beta issues closed by Spring Break
* After Spring break you will work on usability and presentation: make the website nice, easy to use, work on mobile.

### Feb 10

Have a unit test. Are using [ghostinspector](https://ghostinspector.com/) for behavioral testing.

Can show a 3D brick, custom made. Will be using custom models.

For final, show client's obj model alongside your own model of brick.

For next meeting:

* Demo

### Jan 27

For this class, the app should probably focus on showing multiple types of bricks (etc) while letting user enter text on it. In this class we are not concerned with getting the text to "look just right" on the brick.

Also, we want a stand-alone website.

For next meeting:

* Have at least one test in repo: research testing frameworks
* Add feature Issues and associate with Beta milestone. We will discuss next time.
* Consult Bridgette (TA) about automatically adding text to brick.

### Nov 18

Demo: pulls products from database, shows a static page with a rotating cube.

Deployment works, not demoed.

Basics of final demo are there. It would be good to show products page, then user clicks on a product, then product page shows details and a rotating brick.

Update architecture document: to include URLs and database schema.

Recommend: during break I recommend you go back and read a book/do tutorials on .NET MVC development to reinforce what you have learned and better understand how to organize your project code for next semester.

### Nov 4

Sagar did not attend.

Need to remove .vs from git.
git rm -r .vs
git add -A .
git commit -m "getting rid of .vs"
add a .gitignore [file](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore)
git push

Current code puts up hello world.

[vs online](https://www.visualstudio.com/)

Client has not released 3D model. If you can't get the model, just find out what format the model is in and use some other model using the same format.

Team is running behind.

For next meeting:

* Demo: have database working (show list), integrate 3D library.

### Oct 21

Sagar did not attend.

Client likes to use OBJ format. 

[OBJ viewer](http://masc.cs.gmu.edu/wiki/GViewer)

**check out Bridgette's recommendations in your Slack channel**

Options:

1. Using obj viewer above, and add letter to .obj file at runtime. For this we will need a library that can parse obj file and modify it programmatically (ASP, C#).
2. Get 2D view of brick, then use HTML to put letter on top.
3. [three.js](http://threejs.org/docs/#Reference/Core/Object3D) might be able to read OBJ files? If so, we can read the object into memory and then add letters to the model in memory. You will then display it. 

For December demo:

1. Deployed ASP.NET app, on the Internet. (azure)
2. Should list products
3. Show a 3D model: use 3rd party viewer

For next meeting:

* Source control milestone: everyone push/pull/commit/run from github

### Sep 23

Brick file?

Ask Bridgette. @parsonsbatsc


Client uses ASP.Net so, we are going with that.

For next meeting:

* Learn [ASP.Net](http://www.asp.net/mvc/overview). This will take long, start now.
* Everyone should have an Asp.net Hello World running in their laptop. 

Answer these questions:

* What software they are using for building the models? 
* What plugin runs the viewer? what data formats can it read?
* Can the viewer be updated dynamically?
* Otherwise, investigate webgl js libraries, [three.js](http://threejs.org/docs/index.html#Manual/Introduction/Creating_a_scene), see if someone has written a plugin that reads in a model in the format you need, otherwise you can just draw the brick yourself.


### Sep 9

Will meet with client tomorrow.

Common frameworks:
* laravel- php
* google app engine- Python & Java
* Rails
* node.js meteor.js

See [hotframeworks](http://hotframeworks.com/) for the current top-10 list.

For next meeting:

* Rough Design milestone.
* Figure out technology stack, ask client.
* Start learning about your chosen platform, do tutorials.