## What is context?
The context is defined by the access to values of this, variables, objects, and functions.
So there are two phases:
1. Creation phase
2. Execution phase

### Creation phase
The creation phase is when a script is executed for the first time, it will create, as they say, a global execution phase. This means that during this phase it does the following tasks:
- It creates a global object. Window in clientside and global in node.js
- It creates a global object binding that connects to for example window `this.window`
- Reserves a bit of memory for storing variables and functions (more about this in my research about hoisting).

So variables will return undefined but the variable itself is already in memory, so are the functions that are not yet executed.

![Creation phase](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/context/creation-phase.jpg)

### Execution phase
After the creation phase, we move into the execution phase.  
It starts by executing the code from top to bottom. In this phase the undefined variables get their values assigned and functions get executed.  
  
![Execution phase](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/context/execution-phase.jpg)
  
Every time there is a call to a function it creates a functional execution phase.  
Instead of creating a global object like in the creation phase, it creates an argument object which contains a reference to all the parameters that are going into the function. This means that the parameters are still undefined.  
  
![Functional execution phase](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/context/functional-execution-phase.jpg)
  
These functional executions then get added to the Execution context stack. This stack is like a list of function calls which he executes one at a time. When the function gets executed it then passes a value to the parameters and so the function gets his data to work with. When one function is completed it moves to the next function call and so on.
  
![On exection](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/context/on-execution.jpg)
  
## Resources
Mishra, R. (2020, April 20). Execution context, Scope chain and JavaScript internals. Retrieved 9 June 2020, from https://medium.com/@happymishra66/execution-context-in-javascript-319dd72e8e2c#:%7E:text=Execution%20context%20(EC)%20is%20defined,to%20at%20a%20particular%20time.  
  
JavascriptTutorial. (2020, January 30). Understanding JavaScript Execution Context By Examples. Retrieved 9 June 2020, from https://www.javascripttutorial.net/javascript-execution-context/#:%7E:text=The%20creation%20phase,browser%20or%20global%20in%20Node.  



