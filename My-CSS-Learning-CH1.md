## My CSS Learning CH1
### Professor Steve videos
https://www.youtube.com/watch?v=KFKScNHa-8M&list=PLyuRouwmQCjl4wTSNbb8RTKZuyMhoIxBe&index=1

### CSS Box Model

```CSS
/*The height and width of an element is the content area
Outside that is Padding, Margin, Border*/

p{
  padding 20px; /*same bg color as content area*/
  border: 10px solid red /*we specify color*/
  margin: 30px /* Always transparent. When margin overlaps top and bottom, the largest is what gets applied*/
```

Every element has these 3 layers around them. Padding, Margin, Border


### CSS Height Vs Line height
Line height in a paragraph sets the height of each line.<br>
The height property sets the height of the entire element.

```CSS 
html{
     font-size: 20px;
}
/*html here is the root element*/

h1{
    font-size: 3rem; 
/*this is 20px (root element) x 3 = 60px*/
    line-height: 2 
/*Using just a number then multiplies the font-size by that number i.e. 60px x 2 */
}
/* Target number for line height is 1.5-1.6 ish can go down to 1.2 and up to 2ish */

Height is the height of the content area box

```
### Display vs Visibility

```css
  .class{
        visibility: hidden;
}
/*does the same as: 
color: rgba (0,0,0,0);
opacity: 0;
*/       

This is different from 
     .class{
     display: none;
} 
/* in this case the block disappears and everything underneath shifts up */
```

### Float and Clear
Images are inline elements like anchor tags (as opposed to block)
```css
.one img{
float:left;
}
/*wraps text around the image*/

.one img{
float:left;
margin-right: 3rem;
margin-bottom: 1rem;
}
/*Adding space around the image*/

.two {
clear:left;
}
/*clear left = drop text below things that are floated left in the box above 
i.e. bottom line of the image above if the image in the element above is too big for the text content box*/

/* can use both for right or left*/
```
Here we see the image has been floated right and spills out the bottom of the text area...<br>
![image](https://user-images.githubusercontent.com/72265437/158354496-ccf69d49-3ee5-4249-aacc-42414de85899.png)

How to get to this?...<br>
![image](https://user-images.githubusercontent.com/72265437/158354735-e1bee43c-abfc-40e8-b8b7-76b792b46b91.png)

```css
.two{
  background-color: gold;
  overflow: auto;
}
```
### Text Shadow
```css
text-shadow: 2px /*horizontal*/ 2px /*vertical*/ 4px /*blur radius*/ #bada55 /*color*/;
 
/*To add a second shadow, use comma and do another one*/ 

text-shadow: 2px 2px 4px #bada55, -2px -2px 2px red ;
/*Negative values move shadow right and up*/
```

#### Note if there are spaces between properties you are applying all the values, if there are commas between then you are picking from a list, but if you have both then you are applying multiple sets

### box-Shadow and Hover
Same as text shadow

h1:hover{
   box-shadow: 2px 2px 4px rgba(0,0,0,0.5)
}

/*Shadow that appears when hover over happens.  Original disappears*/

### Border shorthand
border: 1rem solid olive <br>
This is shorthand for border-width border-color and border-style<br>
Also have border-left-color:green, border-left-style: dashed and border-left-width: 5px<br>
Also border-top:none; 

### Border radius
border-radius:20px; adds curve to all 4 corners <br>
border-radius: 20px 40px 1st and third opposite corners <br>
border-radius: 10px 20px 30px 40px all different <br> <br>
border-radius: 20px / 100px;  This does all for corners and each time the box is 20px wide and 100px tall from which to draw the circle
border-radius: 20px 30px 40px 50px / 100px 200px first(20px) and third(40px) get height of 100px and the other two get 200px

### Pseudo Class vs Pseudo Elements
Special condition that applies to the element for it to apply.  Existing element that's having some change done to it under some condition e.g. when hovered over

#### Pseudo class
```css
:hover
:active
:link etc etc

p:hover  changes paragraph when hovering

input: optional{
margin: 2rem;
}
input: checked{
margin: 4rem
}
```

#### Pseudo Elements
Creates content

![image](https://user-images.githubusercontent.com/72265437/160113581-8d4cc609-7c06-4645-8f63-db85a920cf9e.png)

###  :nth Child Selector
Editing elements using css when there is not a class or an id in the html

![image](https://user-images.githubusercontent.com/72265437/160117585-e34f119e-21cb-464e-a4fb-6aa310cb8694.png)

If you want to access the first element in .main (which is not a child but a different type)...

![image](https://user-images.githubusercontent.com/72265437/160118140-db58de95-4631-4144-88b0-d55254fd8810.png)


## Skip ahead to No23 
### Understanding CSS Position

position:  static|absolute|relative|fixed|sticky <br>

#### Relative
Changing the position to relative allows you to move the element around relative to it's original position leaving the original space where it was...
![image](https://user-images.githubusercontent.com/72265437/160124240-b1266b20-ac52-441a-aa9e-15125cf0936d.png)

#### Absolute
Shrinks down to the size of its content.  You also lose any reference to anything else. <br>
The element is removed from the page, the rest of the layout is made.  Then the Absolute element is put back.

![image](https://user-images.githubusercontent.com/72265437/160126736-6036c536-4d54-4853-bfe9-21cb7a585bad.png)

In the case below the "top" 50px is applied from the top of the screen
So there is 1rem of margin and 50px from the top of the screen to push down
![image](https://user-images.githubusercontent.com/72265437/160146669-b40f2869-363b-4859-8848-4f0ac28967c6.png)

With, if you use the top/bottom/right/left that makes absolute behave differently to relative. <br>
With absolute you can affect the size of the box because you are shifting the box relative to the top/bottom/side of the screen (with relative, you are moving it relative to its original position)  
![image](https://user-images.githubusercontent.com/72265437/160147698-86e01033-b167-4545-9692-621cb6fb813a.png)

#### Fixed
Fixed is the same as absolute except that when you scroll with the mouse, it maintains its position relative to the top corner of the viewable area.

#### Sticky 
Sticky is like fixed but stays on the screen within a certain area before it disappears.

#### Static
Static is the default position.  e.g.Margin-top: 5rem just pushes it down and everything that's below it

### Position Sticky
![image](https://user-images.githubusercontent.com/72265437/160152154-0bac216c-5c27-4a85-b335-28970ac06aee.png)

### Combining position Relative and Absolute
With absolute the elements below shift up to fill the empty space<br>
Remember with absolute the element gets removed and put back on after the layout has been made

The inside box element is set to absolute and the outside relative.  The box gets connected to the main as you move left:15rem
![image](https://user-images.githubusercontent.com/72265437/160158896-41babba2-a4e5-47b6-8b83-abe354f3635e.png)

Below the absolute element abs was added as a pseudo element.  <br>
When you change the relative position of the footer, the absolute element moves with it.<br>  
It's in the top left corner because of top:0 left:0
![image](https://user-images.githubusercontent.com/72265437/160159630-853dc4ed-7cf1-40e7-a0a2-dd960d28c0b9.png)

### CSS Backgrounds
This bit was quite tricky.  I will refer back to this when I come to working with backgrounds
![image](https://user-images.githubusercontent.com/72265437/160801959-503fc192-6a67-4281-bcdc-62a082c559f0.png)


### Columns
column-count sets the number of columns<br>
column-width sets the minimum width before resuming back to a paragraph
![image](https://user-images.githubusercontent.com/72265437/160827343-8fc40ee8-169d-4ad5-bd09-9f986a18d6e7.png)

column-count: 2;<br>
column-width: 250px;<br>
Shorthand.... columns 2 250px<br><br>

column-rule: 1px red .... puts a red | between columns<br>
![image](https://user-images.githubusercontent.com/72265437/160828454-5bb263e7-aca7-4260-8f3d-1e5dc60c7ebf.png)

If you want the heading to go across the columns then use column-span
![image](https://user-images.githubusercontent.com/72265437/160829017-3ad4147e-f162-41f0-ba06-6ee46855e5bd.png)

![image](https://user-images.githubusercontent.com/72265437/160829186-71b9b398-88b8-4d94-9607-b4cae8274df4.png)

### Variables
Here the --COLOR variable has been created to store the cornflowerblue color.

![image](https://user-images.githubusercontent.com/72265437/160835679-3c0e492e-cae9-44b6-a1b4-2d44b291b9ff.png)
Below the inline style overrides the value that comes from the :root/the top/the parent/the document<br>

![image](https://user-images.githubusercontent.com/72265437/160836802-1b6a078d-d7fc-4877-84f0-33671b266b10.png)

We can run script using an event listener to change the color variables in JS.
When the DOM content is loaded<br>  
let html = document.documentElement;  (The document element is the html tag/:root - if we wanted the body tag it would be document.body)<br>
Then use the setProperty method (property name followed by the value to set it to)
![image](https://user-images.githubusercontent.com/72265437/160838411-62752a09-cf80-4c65-92ce-2dc9effb471b.png)
