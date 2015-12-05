###Website URL Architecture and Page Design/Purpose
* [zverse.azurewebsites.net/Default](http://zverse.azurewebsites.net/Default) - Home page and introduction to our client
* [zverse.azurewebsites.net/BrickDisplay](http://zverse.azurewebsites.net/BrickDisplay) - Proof of concept 3D window and database entry
* [zverse.azurewebsites.net/Contact](http://zverse.azurewebsites.net/Contact) - Contact information for our client
* [zverse.azurewebsites.net/ProductList](http://zverse.azurewebsites.net/ProductList) - Full page interface with our products database
* [zverse.azurewebsites.net/](http://zverse.azurewebsites.net/) (index.html) - 3D window for final brick model (Only works in Firefox due to plugin and setting differences between browsers

###Database Schema
####Categories
* Categoryid
* CategoryName
* Description

####Products
* Productid
* ProductName
* Descrption
* Image
* UnitPrice
* Categoryid

###Code Architecture for final page
![](http://i.imgur.com/fDgFo2t.png)

Link to actual XML file: https://www.dropbox.com/s/nln66ixpqfjx3es/ZVerseTestUMLDiagram.xml?dl=0

To view it:
- Go through above link
- Download the file
- Go to https://www.draw.io/
- Open the file you downloaded