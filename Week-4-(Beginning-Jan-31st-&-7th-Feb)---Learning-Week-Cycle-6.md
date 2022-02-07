## Week 4 (Beginning Jan 31st) - Learning Week Cycle 6

### GCSE Computer Science
How to use subprograms

#### Takeaway learning 
There are two main types of subprograms
1. Procedures
* Carry out a task
* Provide structure <br>
2. Functions
* Carry out a task AND return a value
* Create reusable program components

***

### MIMO mobile app
Extending Classes (inheritance)

#### Takeaway learning
To inherit features from a class we use the **extends** keyword in the class definition...

```js
class Animal = {
  constructor(name) {
     this.name = name;
  }
 }

class Dog extends Animal {
}
```
Dog becomes a subclass of the Animal class(superclass).

***

### Professor Steve
for...in Loops
While and Do...While Loops

#### Takeaway learning 
```js
for (let prop in object){
console.log(prop)
}
//OUTPUT lists the keys

for (let prop in object){
console.log(object[prop])
}
//OUTPUT lists the values
//NOTE we cannot use object.prop or object["prop"] because we are only using prop as a variable
//prop is the container to hold each of the values instead of i as the counter in an array for loop

```
Can also use the for...in loop in Arrays
```js
for (animal in arr){
  console.log("At index", animal, "we have", arr[animal])
 }

//OUTPUT 
//At index 0 we have cat
//At index 1 we have Dog
//At index 2 we have snake

 //OR console.log(`At index ${animal} we have ${arr[animal]}`)
``` 

```js

let total = 0;

while( total < 30){
   total += Math.floor(Math.random() * 5) + 1
   console.log(total)
}

/*OUTPUT
3
8
10
15
18
21
23
28
30
*/

```

let total = 30;
do {
   total += Math.floor(Math.random() * 5) + 1
   console.log(total)
} while( total < 30)
  
//OUTPUT 
//33

// The do bit always happens once

```
***


### Codewars Exercise (Level 8)


#### My Solution


***

### JS Practice


#### My solution



***

### Udacity (Object Orientated JavaScript - Free Course)
#### Takeaway learning

***

## Code Signal

#### My Solutions

