## My CSS Learning
### Professor Steve videos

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