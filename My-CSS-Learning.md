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
}

```