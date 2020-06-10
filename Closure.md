## What is closure?
So in a previous research we talked about scope. Closure has a lot to do with the lexical scope.   
A closure has a function, also called the outer function, and an inner function or even multiple. This inner function still has access to the variables defined in the outer function. So the inner function creates a closure over the outer function.  
An example:  
```
function sayName(x, y) {
    let age = 29;
    console.log(sayFullDetails());

    function sayFullDetails() {
        return x + " " + y + " " + age;
    }
}

sayName('Nathan', 'Neelis');
```
So in this example, I execute the sayName function with 2 arguments. These get accepted in the function by the x and y parameters. But the x and y parameters are used inside of the inner function. The inner function has access to these parameters to do with as the inner functions states. 