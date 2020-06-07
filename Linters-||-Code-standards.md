### What is a linter?
A linter is a tool that helps to find errors in your code. Errors can be programmatic or can be stylistic.
Its goal is to write more consistent code and avoid bugs. 
As a user you can download common configurations or write them yourself. Or change a downloaded configuration to your liking.

### Enforce a style code;
You can write "rules" for your own code. A linter will help you code by those rules. For example; 
if you want to be consistent in using single quotes instead of also using double quotes, then you can write a linter rule.
Whenever you are using the double quotes it will give you a warning or an error depending on how you set your rule.


### Common linting tools;
I found that the starting guide of ESlint was very helpful.  
I also looked at Prettier and came to the conclusion that I wanted to try this one out.  
It seemed accessible even for someone still learning to code JavaScript.  
And the statement that people shouldn't be discussing how code should look like but just use prettier was a very solid argument.  
Maybe it's an idea to use both prettier and ESlint in the future.  


### How to integrate this into your project
First, you need to decide how you want your code to be consistent. 
Make some basic rules like: Single quotes, use a semicolon,  write the code in ES6.
Along the way, I can always add more rules when I'm getting more confident in JavaScript.


### Syntax & stylistic errors.
Syntax errors are the errors that will fail your code from working. For example, an incorrectly written function, or wrongly spelled variable names.
Stylistic errors however are there to help you write your code consistent. As mentioned above, it handles a set of rules that will help you be consistent. 


### Conclusion
As of this moment, I still don't feel comfortable using a Linter. Setting up ESLint was a bit confusing because I got really confused by the questions you have to answer when you set up the dev dependency.  But in the end, I got there and I could start setting up my eslintrc file with my specific rules.  

Apart from my rules, I still got a bunch of errors working in the Back-End JavaScript which annoyed me a lot.
Hopefully, once I get started on my client-side Javascript my linter will actually be useful.
  
I also read the documentation on Prettier. And this was actually something I got very excited about.
In a [Youtube video](https://www.youtube.com/watch?v=hkfBvpEfWdA) the founder of Prettier introduced this code formatting function. He talked about how everyone writes in his own style of code, and that there are many unnecessary discussions about how code should look like. And Prettier is the solution, don't argue which code is better, just use prettier. And that is what convinced me to use it. 
  
To finish my Conclusion: 
I started using ESLint with some basic rules, because of its extensive documentation. I also use Prettier to format my code. It is still a work in progress, along the way I probably write some other rules in my ESLint book that will help me write better code.  
  
![Prettier](https://media1.tenor.com/images/8499d1a678b3ec4ce365044239f7b2bf/tenor.gif)

## My Code standards
I started off with making some basic rules;

### ES5 or ES6
Mostly ES5 because I am still learning to write my code. 
In the future, all my code should become ES6. But for now:  
* I am using Const / Let instead of VAR
* Functions are written in ES5 for now
* For loops are still written instead of ForEach
* Where there is more logic to use ES6 or higher, it is accepted. 
For example this async / await function. This was cleaner and easier to write than a lot of callback functions.

```
async function home(req, res, next) {
    const allData = await db.collection("friendshipData").find().toArray();
    const myData = await db.collection("friendshipData").findOne({
```
  
### Double Quotes
code example:
```
const namePerson = "nathan";
```

### Always use a semicolon
code example:
```
const inputElement = document.getElementById("profilePicture");
inputElement.addEventListener("change", handleFiles, false);

function handleFiles() {
    const fileList = this.files; /* now you can work with the file list */
    document.getElementById("fileInfoText").innerHTML = "Your upload: " + fileList[0].name;
}
```

### Indenting
For indenting, I am using the Prettier package. 
Code example:
```
function logout(req, res, next) {
  req.session.destroy(function (err) {
    if (err) {
      next(err)
    } else {
      res.redirect("/login")
    }
  })
}
```
### Whitespace
After the () from a function always a space before the bracket.  
Example:
```
function login(req, res, next) {
```
### If else statements
The formation of if/else statements are also made by Prettier and look like this:
When you close the IF statement, open the ELSE statement on the same line, so you get `} else {`
```
  function done(err, data) {
    if (err) {
      next(err);
    } else {
      res.render("register.ejs", {
        data: data,
        user: req.session.user
      });
    }
  }
```
### Objects
Objects are written under each other. Example:
```
let nathanProfile = [{
        profileId: "Nathan1990",
        firstname: "Nathan",
        lastname: "Neelis",
        age: 29,
        location: "Alkmaar",
        interests: ["Mountainbike", "Swimming", "Games", "Movies"],
        description: "Some story about me",
        profilePicture: "039212313312.jpg"
    },
    {
        profileId: "Nathan1900",
        firstname: "Nathan",
        lastname: "Neelis",
        age: 29,
        location: "Alkmaar",
        interests: ["Mountainbike", "Swimming", "Games", "Movies"],
        description: "Some story about me",
        profilePicture: "039212313312.jpg"
    }
];
```





## resources:
FreeCodeCamp. (2019, 8 September). What is Linting? Code Linting in JavaScript Explained with example tools. 
Geraadpleegd op 23 mei 2020, van https://www.freecodecamp.org/forum/t/what-is-linting-code-linting-in-javascript-explained-with-example-tools/14680

EditorConfig Team. (z.d.). EditorConfig. Geraadpleegd op 23 mei 2020, van https://editorconfig.org/

ESLint. (z.d.). Getting Started with ESLint. Geraadpleegd op 23 mei 2020, van https://eslint.org/docs/user-guide/getting-started

ESLint. (z.d.-a). Configuring ESLint. Geraadpleegd op 23 mei 2020, van https://eslint.org/docs/user-guide/configuring

Facebook Developers. (2017). ⚡️ - James Long - A Prettier Printer (plus bonus clip!) - React Conf 2017 [Videobestand]. YouTube. 
Geraadpleegd van https://www.youtube.com/watch?v=hkfBvpEfWdA

Prettier. (z.d.). What is Prettier? · Prettier. Geraadpleegd op 23 mei 2020, van https://prettier.io/docs/en/index.html

Tenor. (n.d.). Prettier [GIF]. Retrieved from https://media1.tenor.com/images/8499d1a678b3ec4ce365044239f7b2bf/tenor.gif  
