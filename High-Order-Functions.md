## What is a higher-order function?
Higher-order functions are functions that use other functions.  
They can use a function by accepting them as an argument or by returning a function.

For example:
Accepting a function as an argument:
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