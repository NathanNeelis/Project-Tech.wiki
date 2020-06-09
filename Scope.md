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


