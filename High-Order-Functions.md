## What is a higher-order function?
Higher-order functions are functions that use other functions.  
They can use a function by accepting them as an argument or by returning a function.

For example:
Accepting a function as an argument, also known as an callback function:
```
function search(req, res, next) {
  db.collection("friendshipData").find().toArray(done);

  function done(err, data) {
    if (err) {
      next(err);
    } else {
      res.render("search.ejs", {
        data: data,
        user: req.session.user
      });
    }
  }
}
```
This code is part of my Friendship app. It is a function that if you go to the /search page this function will be run. 
1. It looks in my database and finds all objects in there
2. Then the function `toArray()` converts all objects into an array
3. When it has an array, it's going to execute the function done.  
So here you can see that the function "done" can be used as an argument in the function "toArray".
4. Function "done" then renders the search page with the data from the database.

## Built-in Methods
In Javascript there are built-in methods. These are functions that help us write easier and cleaner code. Examples of these built-in methods are: Filter, map & reduce. Before these were built-in features we had to write these functions ourselves. We did that by writing loops. In this research, I will look at each of the above-mentioned methods.

### Filter
Filter is a method that loops over an array and creates a new (filtered) array. The filter function uses another function, also called a callback, to create this new array with only the requested items.

Here is an example of the filter function without the method
```
let userBoardGames =[];
for (let i = 0; i < users.lenght; i++) {
    if (users[i].species === "Board games"){
        userBoardGames.push(users[i]);
    }
}
```

Here is the same example but then written with the filter method:
```
let userBoardGames = users.filter(user => {
    return user.interests === "Board games";
})
```

You can write this code even shorter:
```
let userBoardGames = users.filter(user => user.interests === "Board games");
```

### Map
Map is another higher-order function. Like filter, it loops through an array, but it creates a new array of all the values of a specific property. In this example, I will create a new array of all locations of my users.

Example with the old code:
```
let locations = [];
for (let i = 0; i < users.length; i++) {
location.push(users[i].location);
}
```

Example using map method:
```
let locations = users.map(user => {
    return user.location;
});

```

Or in short:
```
let locations = users.map(user => user.location);
```

### Reduce
The reduce method works a bit different than the filter and map methods.  
Instead of working with just a callback function it needs another parameter. This additional parameter is its starting point. It needs a starting point to know where to start. This starting point can be for example a number, but it can also be an empty array or object.
The things you can do with the reduce method are really broad. I will show some examples below.

Our data pack:
```
const users = [{
        name: "Nathan Neelis",
        age: "29"
        interests: "Cooking"

  },
    {
        name: "Janno Random",
        age: "20"
        interests: "Games"
  },
    {
        name: "Danny Random",
        age: "25"
        interests: "Games"
  }
];
```

  
In this example, we will add all the ages of the users and see what the average age of our users is.

```
const average = users.reduce((total, user) => total + user.age, 0) / users.length;
// 24,67

```

In this example, we will count how many users are interested in a specific hobby, which is closer to our user case of the Friendship app:
```
const count = users.reduce((tally, user) => {
    tally[user.interests] = (tally[user.interests] || 0) + 1;
    return tally;
}, {});
// Cooking: 1, Games: 2,
```

## Resources
MDN. (2020a, January 3). Callback function. Retrieved 7 June 2020, from https://developer.mozilla.org/en-US/docs/Glossary/Callback_function  
  
EloquentJavascript. (n.d.). Higher-Order Functions :: Eloquent JavaScript. Retrieved 7 June 2020, from https://eloquentjavascript.net/05_higher_order.html  
  
MDN. (2020b, January 3). First-class Function. Retrieved 7 June 2020, from https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function  
  
StackOverflow. (2018, November 1). find average of an array of objects. Retrieved 7 June 2020, from https://stackoverflow.com/questions/53106132/find-average-of-an-array-of-objects+  
  
StackOverFlow. (2018, November 1). find average of an array of objects. Retrieved 7 June 2020, from https://stackoverflow.com/questions/53106132/find-average-of-an-array-of-objects  
  
FreeCodeCamp. (2019, October 3). A Guide To The Reduce Method In Javascript​ Retrieved 7 June 2020, from https://www.freecodecamp.org/news/reduce-f47a7da511a9/  
  
Fun Fun Function. (2015a, June 21). Higher-order functions - Part 1 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=BMUiFMZr7vk. 
  
Fun Fun Function. (2015a, June 28). Map - Part 2 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=bCqtb-Z5YGQ  
  
Fun Fun Function. (2015, July 5). Reduce basics - Part 3 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=Wl98eZpkp-c&list=TLPQMDcwNjIwMjCylw4RxG5MJw&index=1  
  
Fun Fun Function. (2015a, July 20). Reduce Advanced - Part 4 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=1DMolJ2FrNY.   