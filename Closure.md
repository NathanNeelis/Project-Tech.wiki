## What is closure?
So in a previous research we talked about scope. Closure has a lot to do with the lexical scope.  
A closure has a function, also called the outer function, and an inner function or even multiple.  
This inner function still has access to the variables defined in the outer function.  
So the inner function creates a closure over the outer function. An example:  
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
  
So what scope really is about, is that you can still access the values of the variables that are defined in the outer function after the function has run. To demonstrate this I have found an example on the internet that showcases this. The example is from [All Things JavaScript, LLC](https://www.youtube.com/watch?v=TznpOmv2BQM).  
```
var funct = function funct(){
    var a = 2,
        b = 3;
    var funct2 = function funct2(){
        console.log(a + b);
    };

    setTimeout(funct2, 1000);
}

funct();
```
So the function "funct" is called and runs, defining values to variables. These variables get logged in the console in function "funct2".  
Then function "funct2" is called as a callback function in a setTimeout. This means that the function "funct" is now completed.  
  
But a second later the data still gets logged in the console. Although it should now be out of its scope since the outer function has already run. So funct2 closes over the scope of funct and continues to have access to it.


## Resources
MDN. (2020f, May 31). Closures. Retrieved 10 June 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures  
  
All Things JavaScript, LLC. (2016, October 3). Demystifying JavaScript Closure [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=TznpOmv2BQM  
  
All Things JavaScript, LLC. (2017, April 19). Private Data on Constructors: A Closure Example [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=6FDTpI9fz9U  
  
You Don’t Know JS. (n.d.). getify/You-Dont-Know-JS. Retrieved 10 June 2020, from https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch5.md  