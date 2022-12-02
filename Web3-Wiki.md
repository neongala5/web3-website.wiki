9/23 notes


09.06 

1. Missing a resource, the drop-down is: Twitter, medium 
2, background, members, inverters & partners are merged into the team (drop-down selection) 
3. Can the following pages besides the first page also have some visual decoration, the pure white background is a bit monotonous 
4. The Partnership is also in the form of pictures (when I find it for you, you can make a frame first) 
5. The product page needs to be discussed and modified. It is not enough to look at it this way (appropriate ps) 
Official website product reference: https://mythx.io/, https://www.certik.com/products/skynet 

09.09 

1 Don't have a pure white background, you need to have a certain visual modification 
 

2. The four pictures of the product part and the explanation of the text 

 

09.12 

1. Change the background of the copy to about us (remember to modify the tab above) 
2. Delete the two parts of members and partnership (the above tab is also modified) 
3. Add the team background part (put the team background logo, the logo I will send you the ppt  

separately) 
4. Delete the contact button (next to the tab in the upper right corner) 


0929 (driver: jax  navigator: joanne)

For the Jumbotron (the part under the navbar) 

It is not perfect now 

Still need to: 

Make the gif more smooth 

The expected performance of gif is 

"move the mouse on it"-expand 

"move the mouse out"-close 

Need to change the position of text to the bottom left-->flexbox->.box 

Need to reformat the font of the text 

For the Navbar, almost done, just need to fill out the link we need 


0930 (driver: carlos  navigator: joanne)

Fix css issues in cards. 

1006 (driver: joanne  navigator: Jax)

Discard the previous design of the JumbotronStuff
Decide to use the flexbox to show the Jumbotron
Still working on the presentation of flexbox.


--------The next few wiki entries come from working what we forked from iamjoel:---------

10/18 notes:
Driver: Jax  Navigator: Carlos
Examine current code and determine best course of action to speed up load times. 
We are using these two sites to measure load speed and performance:
https://pagespeed.web.dev/report?url=https%3A%2F%2Fneongala5.github.io%2FMetaSecurity%2F&form_factor=desktop
https://tools.pingdom.com/#60fc01ba2d800000

The two sites to compare:
Our site: https://neongala5.github.io/MetaSecurity/
Their site: https://iamjoel.github.io/MetaSecurity/

10/19 notes:
Driver Joanne Navigator: Carlos
Look into different ways of converting current code.
We determined that woff2 fonts would be fastest for our purposes. 

10/20 notes:
Driver: Carlos Navigator: Joanne
Converted Fonts to woff2
Converted some svg images into base64 strings
Compressed css files.

Results: 
50% decrease in size, 
26% decrease in load time, 
23% decrease in calls needed to be made
![improvmeent](https://user-images.githubusercontent.com/91646589/197223044-4b139926-6547-4b6c-a704-9d67b6a130fb.JPG)

10/28 notes:
We tried one website to measure the mobile speeds. We will continue to find different tools to measure this speed more accurately, but here are our initial results using one tool:
![compare](https://user-images.githubusercontent.com/91646589/198682811-5e90cbac-349b-4502-82b0-8535cfbf4fd0.JPG)

11/11 notes: We were instructed not to do anything this week.


--------The next wiki entries come from our own project:---------

11/18 notes:
It was decided to go back to using our once abandoned code for the demo. Automated tests are needed.

11/25 notes:
It was decided to use python with selenium for our tests. However we have not figured out how to do that yet. 

12/1 notes: Finished pushing up automated tests and tagged the master branch as our final submission




