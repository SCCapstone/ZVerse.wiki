##4/24/2016

Finished the navbar issue. It no longer covers content of our web page when the window size is smaller.
I also added some comments to the files I have edited.

##4/20/2016

My SendGrid (email service) account was suspended because the account credentials were shown in the web config of our public github repo, so I had to change it back to private. I moved them from the web.config file and added the account and password keys to the Azure Portal so there won't be any problems on the deployed site.

##4/11/2016

I closed the password reset issue which includes email verification when a user registers a new account and password reset button that sends them an email to reset it if they forget.

##4/6/2016

I added some new issues to ConTextual's project and assigned myself new issues from our list.

##4/3/2016

With help from the group, we figured out that the uploads weren't working on our azure site because the folder they were being sent to was empty and did not get deployed with the rest of the files. They are now saved to a different folder that has our other javascript files in them so uploading works successfully on our azure website. The uploaded files are stored in the database with other default parameters so that the new uploaded 3D model has full functionality on the site.

##3/23/2016

Finally got it working on an older laptop I have. I've been looking at all the changes made to our project since I haven't been able to see it lately and researching Azure Blob Storage so the admin can upload javascript files to our deployed site.

##3/16/2016

After many hours of troubleshooting I still haven't found the answer. None of the solutions online work for me. I get an occasional error with IIS Express, but otherwise get different SQL Server errors. I emailed our TA who was very helpful but still no solution.

##3/6/2016

Now neither my branch or master will run and I have not made any changes. It tries to load but exits after a few minutes with SQL Server error. I haven't been able to find a successful solution online after trying many different things.

##3/1/2016

More issues have come up with SQL Server. Now I can run my personal branch, but master will not run after pulling new changes. Working on fixing the issue by researching errors as they come up.

##2/23/2016

I finally solved my issues with SQL Server and fixed the web config file so my branch doesn't crash. I created the admin login and admin-only page. The admin page is blank for now and is only visible when logged in with zverseAdmin@zverse.com.

##2/19/2016

I ran into some computer issues. My SQLServer stopped working after no changes were made and will not reinstall properly.

##2/16/2016

Everyone was assigned multiple issues. I have been working on implementing the login page and making an admin login.

##2/2/2016

The group met as usual to discuss our progress. I am going to continue working on formatting our final page and also look into writing text on an OBJ file. I created a new tab for our brick display for testing purposes.

## 1/26/2016

I created a new tab for our web page on a local repo that clearly shows the sections that our final product will be divided into when we consolidate all pieces into one web page. I created a new .aspx file and modified Site.css, but will not add these changes to my branch or push them until I figure out how to include pieces of our project into each div tag.

## Start of new semester ^


## 12/7/2015

I made our group's presentation slides for demo this weekend and sent them to the group.


## 12/4/2015

Met with the group. Getting the database to work on our Azure web page had many roadblocks but they finally got it working. Now I just need to make the powerpoint for our demo.


## 12/1/2015

I started working on our future page layout with everything under one tab as shown in our advanced design. Continuing to pull Sagar's branch to get the latest updates on the obj file loader and help him figure out the issues.


## 11/29/2015

I pulled from Sagar's branch and was able to view the brick when opening the file seperately. However it still appears only black and does not work when we run it on our web page in visual studio. I researched this and tried different variations of our code for a while but could not make any notable changes to the brick appearing in it's real color or viewing through VS.


## 11/19/2015

Learned how to create a database for our recommended items list and began to add items to it. However, Ming pushed to master shortly after and had the database code written and looking good on our web page.


## 11/13/2015

I met with Daniel to make sure I could pull the updated files from github and run the older version in visual studio (4.5.2). I am working on creating a database in ASP.NET for our demo.


## 11/9/2015

Met with the client to discuss the project and what our next steps should be. They gave us the necessary files and told us what their main focus was (the 3d brick model).

Still getting familiar with github


## 10/26/2015

I'm continuing to learn about ASP.NET. I watched the Git and GitHub video for the next milestone.
The group is still waiting to hear back from our client.


## 10/19/2015

I watched the Design Patterns lecture and created a ASP.NET Hello World 


## 10/12/2015

I have been researching and watching videos on ASP.net and installed Blender.
I also watched the Development Methodologies Lecture.


## 9/21/2015

### Milestone 5

This week the group met to discuss our rough design options and what we need to research.
I watched the Design Principles lecture and completed Rough Design #3.


## 9/14/2015

### Meeting with Client

The whole group showed up to attend our first client meeting. The client gave us some new projects to choose from, and we decided to pursue the brick app. This will be a user friendly app that shows three lines of text on a brick (that looks like it's engraved) as the user enters it in real time. We will be using WebGL, but have not decided on a framework for the UI yet.

I watched the required lectures and started research after hearing back from the client in Ming's email.


## 9/1/2015

### First Team Meeting

The first meeting was very successful. We exchanged contact information and decided GroupMe would be our primary form of communication. We discussed the project, established roles, and set up our slack channel and github accounts. Our project's objectives are pretty clear so far, but we will find out more at the client meeting on Thursday morning.

I took notes on our project and our initial decisions, and added the github integration to our ZVerse slack channel.