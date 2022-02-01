## Week 4 (Beginning Jan 31st)   Learning Week   Cycle 5

### GCSE Computer Science
Arrays

#### Takeaway learning 
Arrays are like a variable containing more than one item of data. A contiguous part of memory is allocated to storing the data.<br>
1-dimensional arrars are like a column and 2-d arrays are like tables. A 3d array can be visualised as a cube. <br>
A 4-d array could be visualised as a column of cubes.....etc to higher dimensional arrays.

***

### MIMO mobile app
Creating instances

#### Takeaway learning
If we change the properties of a class, all instances will have the same properties as the updated class.<br> 
Constructors can be empty of properties and still run methods.<br>
If there is no constructor written, a default constructor will run instead in the class.<br>
***

### Professor Steve
For loops

#### Takeaway learning
Revision<br> 
_initialize; test; increment__<br>
```js
for(){
}

//for keyword
//parameters
//function

```
***


### Codewars Exercise (Level 8)
Add the isUpperCase method to String to see whether the string is ALL CAPS
```js
"C".isUpperCase() == true
"hello I AM DONALD".isUpperCase() == false
```
#### My Solution
This was a sneaky little challenge that meant I had to do some research.<br>
I discovered that the data types in Javascript are actually objects and therefore you can add methods and properties to them <br>
I found that if you use the console in the Chrome dev tools and enter....<br>
```js
var word = "hello";
console.log(Object.getPrototypeOf(word));

//You get the following....

String {'', constructor: ƒ, anchor: ƒ, big: ƒ, blink: ƒ, …
anchor: ƒ anchor()
at: ƒ at()
big: ƒ big()
blink: ƒ blink()
bold: ƒ bold()
charAt: ƒ charAt()
charCodeAt: ƒ charCodeAt()
codePointAt: ƒ codePointAt()
concat: ƒ concat()
constructor: ƒ String()
endsWith: ƒ endsWith()
fixed: ƒ fixed()
fontcolor: ƒ fontcolor()
fontsize: ƒ fontsize()
includes: ƒ includes()
indexOf: ƒ indexOf()
italics: ƒ italics()
lastIndexOf: ƒ lastIndexOf()
length: 0

//etc etc
//Note that length is not an f function, it is a property of the String object.

//  Doesn't work in VS Code but Dev tool lists all the properties and methods af the String object.
```
This challenge is effectively asking to add a method to the String object. <br>
When that method is called on a string variable, it should return true if it is all in CAPS<br>

```js
//Firstly define the function using the String.prototype object.
//The function name we are being asked to add is 'isUpperCase'

String.prototype.isUpperCase = function(){
}

//Then we want to use the string Object 'this' and return a true if it is equal to the string in CAPS

String.prototype.isUpperCase = function() {
  return this == this.toUpperCase();
};

console.log("BYE".isUpperCase())
//OUTPUT true
```
***

### JS Practice
Determine if a word or phrase is an isogram.

An isogram (also known as a "nonpattern word") is a word or phrase without a repeating letter, however spaces and hyphens are allowed to appear multiple times.

#### My solution
```js
const isIsogram = str => {
  const string = str.toLowerCase();
  let isIsogram = true;

  for (let i=0; i<string.length; i++){
     for (let j=i+1; j<string.length; j++){
        if (string[i]===string[j] && string[i] !=='-' && string[i] !==' '){
          isIsogram = false;
          break;
      };
    };
  };
  return isIsogram
};

```
This took me a little while longer than I would have liked, mainly because I had stuck the return statement within the second for loop by accident.<br>
Carefully thinking throught the nested for loop is not the most intuitive concept in the world the world but it's definitely becoming easier the more I do.<br>
No help required on this one.

***

### Udacity (Object Orientated JavaScript - Free Course)
#### Takeaway learning

***

## Code Signal

#### My Solutions
