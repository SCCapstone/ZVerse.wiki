I have set up an automatic testing suite for the deployed website using GhostInspector.

go to https://ghostinspector.com/ and log in. email breelana@email.sc.edu password zverse.
select ZVerse Test Suite, contains three tests that are running daily to test the functionality of our website. 
One checks the database filtering we currently have in place, one checks the loading of the correct image upon selecting a database item, and one makes sure selecting "home" actually takes you to the home page. They email me when these tests run so I will always know if something failed on any given day. 
If you have questions, ask - Alexa

![](http://i.imgur.com/7A97uYY.png)
^evidence that these tests exist

I have created a Unit Test Project that live within the ZVerseBrickProject solution. 
In the project, there are many methods that involve the items in the database. I have written several tests of these methods and integrate these tests into Visual Studio. To run the tests, you click on Tests on the navigation bar of Visual Studio and then Run all Tests. In this way, all the tests for different methods are automated and can be tested all at once. 
If you have questions, ask -Ming

![](Images/unittest.jpg)
^evidence that these tests exist