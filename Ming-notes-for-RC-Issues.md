## Shopping Cart
Whenever a user clicks the add to cart button on the custom object models, this will add a new product and brick with its inscription into the database. It does not matter whether the inscription is blank or not or is a duplicate.   
Whenever a user click the add to cart button on catalogue page, this will not add anything to the database.   

(not yet implement)   
Product link on shopping cart has not been implemented. Assume there is one on the cart. When user click on the custom object link, the easiest way is take it to the testdisplay.aspx page, which allow them to edit. But this will make a new custom model on the database. Should I allow them to make a new one everytime they edit or should I modify the existing one? 

Allowing them to make a new one is easier to implement as that is the default way. One advantage of this is that it allows customer to make different one and comparing it to the old one without deleting. The other method of saving it over the existing requires a new edit.aspx and a new set of cs code... 

On the other hand, when user clicks on the product link, it should go to the product details page. (not yet implement) 

## Admin page 
Currently in debug mode. At current stage, whenever user create a custom object, it will also show up in the admin page. Because I want to check to make sure that the testdisplay page for custom object is working, so every time you make a custom model with inscription, this will show up in the admin page. 

The toggle button issue:
At first, I plan to use javascript for the toggling the show/hide feature. However, let say you toggle off for hiding. I don't how can I tell the toggle to be in an off position after I move away from the page. If someone can figure out how to toggle in a better than the current way, feel free to change it. 

## Testdisplay page  
The style and font of the text should automatically update whenever you click on the text. This is currently working only on the Mizzou Brick, not on the other two models. As mention earlier, add to cart button does save the inscription text into all the brick, product, and shopping cart database. 

Update: apparently for the other two models, you need to delete the cache and history. This work for clemson plaque but not gamecock cube. I don't know why. 