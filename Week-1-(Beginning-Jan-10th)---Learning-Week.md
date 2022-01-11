## Learning Week

### Craig and Dave vid 
https://www.youtube.com/watch?v=oQAQNKomako&list=PLCiOXwirraUAEhj4TUjMxYm4593B2dUPF&index=68
Data Types and Casting
#### Takeaway learning 
Different data types: Integers, Real(float), Character, String, Boolean
Integers take up less memory than decimals
Casting a character means converting it to an integer.  When you hit a number on the keyboard it needs to be converted to an integer (casting)

***

### Professor Steve
https://www.youtube.com/watch?v=OLXyquuM05Q&list=PLyuRouwmQCjkYdv4VjuIbvcMZVWSdOm58&index=6
Logical operators AND and OR with compound if statements
#### Takeaway learning 
I was already confindent with logical operators and if statements but had to think a bit about how he created the function first and got the function to return true or false in the for loop if the parameter matched the array element. To practice this I created my own:

```js const smoothieFruits = ['banana','raspberry','spinach'];

const smoothieHas = (fruits) => {
    for(let i of smoothieFruits){
        if(i==fruits){
            return true;
        } 
    }
    return false;
}
if (smoothieHas('kale') || smoothieHas('spinach')){
    console.log('contains veg')  
} else {
    console.log('no veg')
};
```

***

### Codewars Exercise (Level 8)
_Create a function that takes an integer as an argument and returns "Even" for even numbers or "Odd" for odd numbers._

#### My Solution

```js 
const even_or_odd = num => num%2===0 ? "Even":"Odd";
```

I found this very easy

***
### JS Practice
_Your task is to convert a number into a string that contains raindrop sounds corresponding to certain potential factors. A factor is a number that evenly divides into another number, leaving no remainder. The simplest way to test if a one number is a factor of another is to use the [modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)._

_The rules of `raindrops` are that if a given number:_

_- has 3 as a factor, add 'Pling' to the result._
_- has 5 as a factor, add 'Plang' to the result._
_- has 7 as a factor, add 'Plong' to the result._
_- _does not_ have any of 3, 5, or 7 as a factor, the result should be the digits of the number._

#### My solution

```js
export const convert = (num) => {
let str = '';
 
str += num%3===0 ? 'Pling': '';
str += num%5===0 ? 'Plang': '';
str += num%7===0 ? 'Plong': '';
return str === ''? num.toString() : str;

throw new Error('Remove this statement and implement this function');
};
```

I completed this task successfully but I'm still unsure about what the throw new Error bit means.  I think it's just part of how it's tested in npm.
I had a look at community solutions and some seemed quite challenging to understand.  I know that I need more practice on array methods and objects.  I will practice these more over time using codewars.