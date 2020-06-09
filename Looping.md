# Loops
**Looping is used for iterating through data by running a block of code repeatedly.  
It loops through until a certain condition is met.  
There are different ways of writing a loop:**

## Basic for loop
```
const names = ["John", "Bob", "Mary", "Joe"];
for (let i = 0; i < names.length; i++{
        console.log('names[i]');
    }
// John, Bob, Mary, Joe
```
So what this code does is:
1. It makes a starting point of 0 `let i = 0;`
2. It sets a condition, in this case, i should be less than the length of the names array. `i < names.length`
3. Then we need to let it iterate. We can do this by saying `i++` or for example `i--`

This basic for loop is also used in my friendship app.  
In the code example below I loop through the data from my database to render profile cards.  
For each object, this code builds a card from the profile picture, first name, age, and location.

```
      <% for (let i = 0; i < data.length; i++) { %>
        <article>
            <a href="/<%= data[i].profileId %>">
                <img src="uploads/<%= data[i].profilePicture %>" alt="Profile photo">
                <h4>
                    <%= data[i].firstname %> • <%= data[i].age %>
                </h4>
                <p>
                    <%= data[i].location %>
                </p>
            </a>
        </article>
        <% } %>
```
  
![gif of app](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/app/friendship-responsive.gif)
  
## for of loop
This sort of loop works about the same as the basic for loop but is written in an easier and cleaner code.  
```
const interests = ["Mountainbike", "Swimming", "Games", "Movies"];
for (hobbies of interests){
	console.log(hobbies);
}
// Mountainbike, Swimming, Games, Movies
```

It takes a value (hobbies) out of interests (array) and iterates through it.  
The first argument in this case (hobbies) can be named however you like.  
The second argument refers to the array you want to filter over.  
According to [codeSTACKr](https://www.youtube.com/watch?v=Kn06785pkJg) this way of the loop is a bit slower than the regular for loop.  

## for in loop
This loop is used to loop through objects and their values.
```
const users = {
        name: "Nathan Neelis",
        interests: "Board games",
        location: "Alkmaar",
        age: 29

  };
for(key in users) console.log(users[key]);
// Nathan Neelis, Board games, Alkmaar, 29
```
So this loops through an object. The variable "key" can be renamed however I like.  
In this case, "Key" loops through the keys from the object and logs its values.  

## Higher-order function loop - forEach
So the for loop can also be used as a higher-order function. This function is called forEach.  
You take the variable of the array and use a forEach function on it. This function takes another function as its parameter, in the example below that function will console log all hobbies out of the interests array.

```
const interests = ["Mountainbike", "Swimming", "Games", "Movies"];
interests.forEach( hobbies => {
 console.log(hobbies);
})
// Mountainbike, Swimming, Games, Movies
```

## Resources
codeSTACKr. (2019, November 20). JavaScript Loops Made Easy [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=Kn06785pkJg  
  
