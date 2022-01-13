## Week 1 (Beginning Jan 10th)   Learning Week   Cycle 2

### GCSE Computer Science
The use of basic string manipulation <br>
Basic file handling operations

#### Takeaway learning 
Basic recap over string manipulation methods I am familiar with <br>
Intro to a program reading and writing data from and to text files (.txt)

***

### MIMO Mobile app

#### Takeaway learning 
Revising the language of 'passing'... We access array elements from within a function by passing the array to the function
***

### Professor Steve
1.Ternary Operator <br>
2. Introduction to Arrays
#### Takeaway learning 
1.I'm pretty confident with this already but good to revise at the beginning of the year <br>
(when using the command prompt...Arrow up on the terminal console repeats the previous command!) <br>
2. Revision of array methods <br>
.push adds an element on the end <br>
.pop removes one off the end <br>
<br>
shift off of the start  arr.shift() removes element 0<br>
unshift on at the star arr.unshift('FirstPlace')<br>

***


### Codewars Exercise (Level 8) Grasshopper - Object syntax debug 


#### My Solution
I debugged the code constaining nested objects<br>
#### Takeaway learning
When you next an object in another object you don't use an equal sign.  Just use a colon as below

```js 
var rooms = {
  first: {
```
***

### JS Practice
The next exercise in the JS track is about "null" and "undefined".  It's a somewhat confusing explanation so will look at a Professor Steve Video for help....
### Professor Steve
Null and Undefined
#### Takeaway learning
Null and undefined are falsy values <br>
Null is something that you put inside a variable to say that there is nothing there - empty, void <br>
Undefined is the lack of something being set

```js
console.log(typeof null);   //object
console.log(typeof undefined);   //undefined

console.log(null===undefined)  //false
// (=== is object equivalency i.e. are these two the same object?)
console.log(null==undefined)    //true
// (== is the value equivlalent?  i.e. both truthy or both falsy?)


var x ;
console.log(x);  //undefined

function abc(){  

};
console.log(abc())   //undefined


function abc(){  
return null
};
console.log(abc())   //null


//If an object exists but a property doesn't e.g.
var x = global.blah;

console.log(x)  // undefined

//If an object doesn't exist
var x = glob.blah;

console.log(x)  //ReferenceError: glob is not defined


//Finally.  Null can be used intentionally

var y = null;
console.log(y); // null
```
### JS Practice
Now I have watched Professor Steve's video, I understand this better.  There is a bit extra added on in the JS Practice...<br>
Optional chaining using the '?'

```js
const obj = {
  address: {
    street: 'Trincomalee Highway',
    city: 'Batticaloa',
  },
};

obj.address.zipCode;
// => undefined

obj.residence.street;
// => TypeError: Cannot read property 'street' of undefined

obj.residence?.street;
// => undefined

//JavaScript only tries to access the nested key if the parent was not `null` or `undefined`.

Nullish Coalescing
let amount = 0;
amount = amount ?? 6;

console.log(amount)  // 6

// If to the left of the ?? is null or undefined then it returns the value on the right (6)
//If not then return the value to the left instead

let amount = 0;
amount = amount ?? 6;

console.log(amount) // 0  (because amount to the left is defined as 0

var amount;
amount = amount ?? 'hello';
console.log(amount) // hello

```
### JS Practice


#### My solution



***

### Udacity (Object Orientated JavaScript - Free Course)
#### Takeaway learning

***

## Code Signal

#### My Solutions
