Closed the "black text is hard to see on background" issue by changing the text color to a dark gray

Worked on the "tabbed display" for a while couldnt get it but I think Ming did.

Closed "click on product image should take user to product details page" issue, updated links

"text follows user drawn path" and "user can place the text exactly where they want" kind of overlap... I would only work on one at a time, the "place where they want" will be easier, so this first. Vidal explains it in the issue comments.

the "multiple fonts" issue. So i created the radio buttons for the different fonts and save the choice into a variable "answer" and then in the set font line in the js files I changed it from a quoted font like "60px Verdana" to just answer and it would show up just very small... I dont think it gets passed correctly. This needs to be fixed but the variable is already there. There is also a complication now with the 3D text, since depending on the text they choose the shadowing text will be different. This should be a sort of if statement.

the "3D text" issue... worked on this a lot and I got a separate layer of dark gray that appears underneath the black text for every object. This just needs to be copied to each text line function, for some reason for me it would only show up for one line even when it was in all of the functions. If this doesnt work on someone elses computer ask Bridgett.

"Better mouse control" issue... I did implement a zoom feature with the scroll and it worked but since the page also scrolled you couldnt control it at all so I deleted it. I did implement a movement by click and drag instead of mouse movement, so that a zoom could be separate. I havent figured out what numbers to change to make the back visible.

"admin page is missing functionality" i fixed the link to the model, and made it a hyperlink. I created a toggle button to replace our current show and hide buttons but cannot update the database. I gave my best attempt, it is commented out and is probably a simple fix. I also fixed the "show if the model is being shown or not" with my toggle button.

