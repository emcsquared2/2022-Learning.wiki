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
Create a function that takes an integer as an argument and returns "Even" for even numbers or "Odd" for odd numbers.
#### My Solution

```js 
const even_or_odd = num => num%2===0 ? "Even":"Odd";
```

I found this very easy