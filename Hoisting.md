## What is hoisting?
The most simple explanation is that variable and function declarations get moved to the top of the ladder to be read first. But that is not what actually is going on.  
  
## Global Scope Hoisting
When you first open a website there is some memory reserved where the variable and function declarations get saved. In the code example below I will show what elements get saved in memory in which are not.
```
console.log(name); // returns undefined because the value does not get hoisted
let name; // This variable declaration gets stored in memory
name = "Nathan"; // The value of the variable does not get saved but is undefined.

function sayName (){ // This function decleration gets stored in memory
    console.log('Nathan')
}

sayName() // the call to function does not get saved in memory
```
When a variable gets hoisted it means that the declaration gets saved in memory but the value does not. So the variable's value as of that moment is always "undefined". 

#### Context
In the previous chapter, I researched: context. And this has everything to do with context.  
Because hoisting happens in the creation phase. Later in the execution phase, the variables get assigned their value.
  
### Advantage of hoisting
The advantage of saving the function declaration in memory is;  
You can execute a function before you have declared it in your code.  
For example:
```
sayName() // this call to function still works although the function declaration is written below.

function sayName (){ // This function decleration gets stored in memory
    console.log('Nathan')
}

```

  

### Function as a value of a variable
But something to keep in mind is that when a function is the value of a variable, the function does not get hoisted. So for example:
```
name(); // returns reference error

const name = function () {
    console.log('Nathan');
}

name(); // returns Nathan in the console
```

## Local scope Hoisting
So hoisting does not only work on a global level but also locally. If you declare a function you have to keep in mind that hoisting works exactly the same but instead of globally, it does the hoisting locally.  
Time for an example!  
```
function sayName (){
   console.log(firstName); // will not work because the value of firstName does not get hoisted.
    let firstName = 'Nathan'
    let lastName = "Neelis"

    console.log(sayFullName(firstName, lastName)); // Does work because the function gets hoisted
    function sayFullName(x, y){
        return x + " " + y;
    }
}

sayName();
```
So in the example above the first console log gives an error because the value is not defined.  
But the console log using the function "sayFullName" does work because the function gets hoisted.  
So local scope hoisting works similar to global scope hoisting but on a smaller level.

## Resources
Sandhu, S. (2020, June 5). What is Hoisting in JavaScript? - JavaScript In Plain English. Retrieved 10 June 2020, from https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1  
  
MDN. (2020c, March 27). Hoisting. Retrieved 10 June 2020, from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting