## Scope 
Each variable (var, let, const) has a scope. Scope is basically the range of access to that variable.  
There are three different kind of scopes;
1. Global Scope
2. Local Scope
3. Lexical Scope

### Global Scope
Global scope is when you are able to access the value of that variable everywhere.  
These variables are defined outside of functions or blocks.  
Here is an example:  
```
let scope = "global";

function show() {
    console.log(scope);
};

show();
// global
```
So when I am in a function, I can refer to the variable "scope".  
So when I execute my function it will console log "global" because it has access to that variable.  
In ES5, where we still used "var" it can, however, be a global scope although the variable is defined in a block.  
Here is an example:
```
if (true) {
    var scoping = "global scope";
    let scope = "local scope"
}

console.log(scoping);
// global scope
console.log(scope);
// Reference error: scope is not defined
```
Also shown in this example is the local scope. This brings me to that type of scope:

### Local scope
The local scope is created by a function or a block. When a variable is defined in a function it can only be accessed in that function. Below here is an example:
```
function show (){
    let scopeOne = "local";
    var scopeTwo = "also local";
    console.log(scopeOne, scopeTwo);
}

show();
// local also local

console.log(scopeOne);
// Reference error: scopeOne is not defined
console.log(scopeTwo);
// Reference error: scopeTwo is not defined
```
So only when the function is executed the console log will log the values of the variables because of the console.log that is defined **in** the function.
The other two console logs will give a reference error because they don't have access to those variables. This is because these variables have a local scope.  
But when you have a function in a function there is a catch, and that is the next topic.

### Lexical scope
When you have a function in a function there is something that is called a lexical scope. When a variable is defined in the outer function it doesnt have a local scope anymore. This is because the inner function also has access to that variable. But it is still not accessible outside of the outer function. This is what we call a lexical scope. Here is an example:
```
function show() {
    let scopeOne = "lexical";

    function showMore() {
        let scopeTwo = "local";
        console.log(scopeOne, scopeTwo)
    }
    showMore()
    console.log (scopeTwo);
}

show();
// lexical local
// Reference error: scopeTwo is not defined

console.log(scopeOne);
// Reference error: scopeOne is not defined
console.log(scopeTwo);
// Reference error: scopeTwo is not defined
```
So in the function "show" there is another function called "showMore". ShowMore console logs both variables. And returns upon executing the show function both values in a console log. Notice that the showMore function also has access to the value of the variable "scopeOne" that is in the outer function. This is the lexical scope.  
In the meanwhile, I also try to console log "scopeTwo" in the outer function while the variable is defined in the inner function. This variable still has a local scope and thus returns a reference error.  
The two outer console logs are not even shown in the console log because of the earlier reference error. But they too will return a reference error.

## Resources
MDN. (2020d, May 31). Closures. Retrieved 9 June 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures  
  
Eloquent Javascript. (2018). Functions :: Eloquent JavaScript. Retrieved 9 June 2020, from https://eloquentjavascript.net/03_functions.html#h_XqQR5FlX+8  