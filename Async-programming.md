## What is async programming?

## Callbacks

So a callback is a function that gets sent as a parameter in another function. 
This means that the receiving function becomes a higher-order function with a callback function. So an example out of my friendship app:
```
function search(req, res) {
  db.collection("friendshipData").find().toArray(done);

  function done(err, data) {
    if (err) {
      next(err);
    } else {
      res.render("search.ejs", {
        data: data,
      });
    }
  }
}

app.get("/search", search);
```
So in this example, 
1. function search executes
2. It makes a connection to my database friendship
3. It finds all my data
4. It converts all my data to an array and executes the callback function "done"
5. Callback function "done" renders the search page and gives it access to all the data.

## Promises

## Async / await

## Error handling