## Shopping Cart
Whenever a user clicks the add to cart button on the custom object models, this will add a new product and brick with its inscription into the database. It does not matter whether the inscription is blank or not or is a duplicate.   
Whenever a user click the add to cart button on catalogue page, this will not add anything to the database.   

When user clicks on the custom object link, user goes to the testdisplay.aspx page, which allows user to edit. But this will make a new custom model on the database. Should I allow them to make a new one every time they edit or should I modify the existing one? One advantage of making a new one is that it allows customer to make different one and comparing it to the old one without deleting. Plus, this is the default way in the code. The other way requires writing an editpage.aspx and another set of c# code. Don't want to go this route. 

On the other hand, when user clicks on the product link, it goes to the product details page. 

## Admin page 
Admin page displays all the existing models. Allows admin to edit the title and price of the model. Also allows admin to hide/show the model or remove it entirely. 

The toggle button issue:
At first, I plan to use javascript for the toggling the show/hide feature. However, let say you toggle off for hiding. I don't how can I tell the toggle to be in an off position after I move away from the page. If someone can figure out how to toggle in a better than the current way, feel free to change it. 

## Testdisplay page  
The style and font of the text should automatically update whenever you click on the text. This is currently working only on the Mizzou Brick, not on the other two models. As mention earlier, add to cart button does save the inscription text into all the brick, product, and shopping cart database. 

Update: apparently for the other two models, you need to delete the cache and history. This work for clemson plaque but not gamecock cube. For gamecock cube to render correctly, you must start typing on the third line first. Perhaps need to redo the gamecock.js file using the other two current working ones? 