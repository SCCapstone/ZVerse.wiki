##5/2/2016
I have helped Alexa fix her broken branch. I began preparing for the demo. 

##4/25/2016
Alexa finds a small bug with the cart total, so I fixed that. I continue to add documentation to all the files. 
##4/18/2016
I have begun to add documentation on all the program files. 

##4/13/2016
I change the shopping cart to include shipping and tax information. I close the issue for the extra footer row on the shopping cart.  

##4/6/2016
I help the group to perform quality assurance on the ConTexual app.  
I figure out the solution to the problem with checkout button runtime error issue. Apparently, it was caused by a missing parameter in the database connection string when Alexa deployed the website.

##3/30/2016

1. I helped figure out what was the upload button was not working on the website. Apparently, if there is nothing in the upload directory when we deploy on database, the directory will not exist. So this bug was fixed. 

2. I helped Alexa figure out the font issue. Apparently, it was possible to just specify the font only in text form in the rendering js file without needing to download the font js file. 

3. I also created a document that describe the progress I have made this week [Notes](https://github.com/SCCapstone/ZVerse/wiki/Ming-notes-for-RC-Issues)

##3/23/2016
1. Shopping Cart and Custom Models Database   
I have finally fixed one of our project bugs. I was able to get the inscription text for each model whenever the user add the model to the shopping cart. 

2. Admin Page  
I allow the admin to edit the title and price of the model. I also make sure that the admin get to see the model preview and show/hide model correctly. 


##3/16/2016
I have fixed the tab interface from the webpage. I have also began changing the database to include the inscription text and implementing the inscription text with the shopping cart. 
 
##3/9/2016
1. Custom Models Database  
I create a table for the custom models into the database. This table contains the location of the js file, description, name, price, and isVisible properety for each model.  I also create a default layout for the custom models page and the product listing of custom models. 

2. Show and Hide Functionality on Admin Page  
I also fix the show and hide functionality of existing models. Beforehand, the show and hide feature did not work after the admin logged off. Therefore, I add a isVisible property to each model, so that the show and hide button will set the value of the isVisible property of the model. 


##3/2/2016
1. Custom Models not rendering in the correct location  
One annoying problem with the brickwithtext layout page was that the webgl rendering of the brick keep appearing on the bottom of the page. I had to change the layout on the brick with text page and change the rendering js file in order to make it appear into my designated div tag. That took a lot of trial and error for this to work. Once I was able to get the brick position correctly, I began adding the description and price onto the page. I also add my shopping cart function .

2. Add Shopping Cart Functionality  
For the shopping cart, I built the shopping cart page that allow user to add and delete item from the cart. It also shows the total price of all the items in the cart. Meanwhile, on the navigation bar, I added the shopping cart tab with a shopping cart icon that also updates with the number of items in the cart.

3. Checkout page  
Lastly, I built the checkout page that empties the shopping cart when the order is completed. 

4. Deployment issues  
For the deployment of the website, I first tried to deploy it, the website fail to load. I consulted Alexa for help, and she and I together tried to deploy the website. I later realized that apparently, Chris switched the default connection string last week. And finally, we were able to deploy the website. 


##2/24/2016
I attend the group meeting on Tuesday. I was not able to attend the Vidal meeting because something happened at home. I told them that I have finish making the shopping cart database. I still need to implement the gui part. 


##2/17/2016
Will be out of town the whole week. Don't think I will have internet access much. 

##2/10/2016
I make sure the unit testing is running on other people's laptops. I began researching how to make the shopping cart and upload features into our website. 

##02/03/2016
I attended the team meeting yesterday. I was still unable to see the brick loading on my desktop. I only had a blue webgl screen, but it seemed to be working on Sagar's laptop. 

I wrote some code to perform unit testing for the methods involving the items in the database. Initially, the unit testing project fail to integrate with the main project code. The only way that solve my problem was by wiping everything in my local github directory and re-clone it from the master. Then the integration works out fine. 

##01/27/2016
I research on unit testing, especially for our database. 

##01/20/2016
We met the first time as a group on 1/19/2016 in this semester.
I discuss with the my team about our goals and our progress in completing the project. I also agree with Daniel Harper's plan for the semester development. 

##01/13/2016
Over the winter break, I did not work much on the project. I research ways for covering obj layer with text. 

##12/04/2015
Sagar, Alexa, Chris, and I met again to try to fix the Azure issue. Alexa tried to follow a Microsoft guy's directions while Sagar and I tried different methods on the web to get the database to work on Azure. We got a lot of false hope during the process, so everyone was quite stressed out. Fortunately, Alexa was able to manage to find a way after four unbearable hours. 

During nighttime, when I pulled from master, the local host of database was broken. This was probably due to Sagar and my manipulation of the files to test different ways during the day. I also found out that the background designs of the website disappeared on local host. I fix those issues. 

##12/02/2015
I generate a product description page for every item. I also add the url link to each item on my product list page so that it will go its corresponding description page. 

During the team meeting, Alexa was having problem deploying the app on the AZURE. I also show Alexa where my database file was since she was not able to view it under VS. I told her that she had to "show all files" in order to see content under the App data folder. Alexa and I was trying to resolve the AZURE issue while Sagar was trying to solve the webgl loader problem. 

##11/26/2015 
I had to change the layout of my product list page in order to add the the images. I also keep testing the webgl code. Unfortunately, I still keep getting a black screen. 

During the team meeting, no one was able to load my database on local host and keep getting an error message about sql server. It turn out that my sql server version was 2012, so I told everyone to download mysql server express 2012 to see whether it will work or not. Luckily, that process wasn't too difficult and all group members were able to see the database I have created. 

##11/20/2015
I managed to fit the zverse logo onto the header. The CSS styling would not work on default, so I had to test the pixel dimensions for the logo to fit correctly. 

First, I spent one day thinking about the design for the ZVerse database. Initially, there seemed to be a problem generating the database on local host. After some research, I found out I need to fix something in the web.config file. With that issue resolved, I created the first product database with sample data for our project. I also created the first version of the product list page. 

Some obstacles to overcome: 
When I tried to pull from Sagar branch with the webgl code, it broke my master branch. Since Sagar webgl was contained within one default.aspx page, I decided to overwrite his changes by merging my branch into master. Eventually, after Alexa and Sagar fix the webgl code, I pulled it back from master and everything work out fine. Unfortunately, I could only run webgl from the project on ie 11, but not on chrome or firefox on my machine. 


## 11/13/2015
I research and find out that the current asp.net 5 project file we have in our repository is still in beta phase and have minimal documentation. From stack overflow, other users clearly stated that asp.net 5 should not be used for production. http://stackoverflow.com/questions/31560538/is-asp-net-5-vnext-ready-to-use

Both Alexa and I seems to have runtime error running asp.net 5, so I decide to implement using asp.net 4.5.2 framework. I found no problem when I switch over to version 4.5.2. Daniel and I met together to replace the new 5.0 solution project file on github with 4.5.2. 

## 11/11/2015
Keep getting a runtime error when I run asp.net project. I attend the team meeting to fix github issues in merging between local and remote repository branches. 

## 11/4/2015
We try to email the client to set up a meeting. I made suggestions for the email. I beging installing Visaul Studio and asp.net on my desktop. 

##10/27/2015
I have cloned the github repository into my local machine. I also push and commit change into the local branch and the master branch. 

##10/20/2015
Look over some asp.net tutorials.  
Run helloWord program. 

## 10/13/2015
Meeting to review the requirement list. We email the client. I contribute in making the requirement list and adding changes to the email for the client. 

##10/7/2015
Go over some WebGL tutorials. 

##10/1/2015
Exams time, did not accomplish much that week. 

## 9/25/2015
I researched the languages we need to use for our project. I also learned to use the balsamiq software. I made the detailed design in Milestone #6 for the team.  

## 9/17/2015
**Team Meeting**   
I reminded the team about the due dates about the rough designs. I discussed with the team about certain aspects about the designs. 

## 9/10/2015
**First Meeting with the ZVerse client**  
I arrived with the team to meet with client. The client described the company's mission and gave us several projects to choose. I contributed in deciding which project was more suitable for our team. Afterwards, I sent an email to the client about our decision and clarified with the client about the programming languages we would be using. I also watched the Design Project Lecture, which was helpful for me to complete the Persona # 1 for the Milestone Four. 

## 9/9/2015
**First Meeting with Professor Vidal**  
We discussed the project status with Dr. Vidal. 
I attended the meeting and reminded myself to ask the topics that Vidal had suggested to the client tomorrow. 

##9/1/2015
**First ZVerse Team meeting**

Team Members:  Alexa Breeland (editor), Chris Clymber, Daniel Harper, Sagar Mistry (captain), and Ming Wong (client representative) 

We established our weekly group meeting time to be Tuesday 5:40 pm, but we could also do Thursday 5:40 pm if necessary. We also exchanged contact numbers with each other and determined that our primary communication method would be through groupme. 

Personal contribution: I created a test issue on github to make sure it work. I also added all the semester's milestones into our project repository. 