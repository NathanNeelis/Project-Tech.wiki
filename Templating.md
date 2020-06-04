## Templating engine

In my Friendship app, I made a lot of use of the templating engine EJS.
I choose to use EJS because of its documentation on how to get started.
I checked out a few others like handlebars and pug but in the end, I felt most comfortable with EJS.
The way of coding in EJS made a lot of sense to me and actually stood a bit out from the regular coding.
For example, while using handlebars, you have to use the accolades but I felt that it was to close to my javascript coding.  
  
In the view folder, you will find my main pages like index, profile, register, and search.  
These pages are build out of includes. Smaller bits of code that you will find in the folder **"includes"**.

![EJS](https://i0.wp.com/frontnet.eu/wp-content/uploads/2020/04/Javascript_Embedded.png?w=526&ssl=1)


## Code examples using EJS in my app
```        <% for (let i = 0; i < data.length; i++) { %>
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

This code lets me loop over all my data in my database. For each object in my database it will render a profile card that exists out of profile picture, first name, age, and location. The whole card is also linked to the profile page itself. 

![gif of app](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/app/friendship-responsive.gif)

### Another code example is my homepage.  
This page exists out of includes.  
I am a big fan of includes, I think it makes your code very structured and that is how I like to work.  
This function is really useful in my opinion. Because of the includes you only have one place to store the code and to change it when needed. After you have updated an include, it will apply the change everywhere you have included the specific part. It saves a lot of time and is less prone to error.
```  
<%- include('includes/head.ejs'); %>

<body>
  <%- include('includes/header.ejs'); %>
  <main>
    <% if (user) { %>
    <%- include('includes/hello-user'); %>
    <% } else { %>
    <%- include('includes/introduction.ejs'); %>
    <% } %>

    <%- include('includes/section_users.ejs'); %>
    <%- include('includes/section_boardgames.ejs'); %>
    <%- include('includes/section_comics.ejs'); %>
  </main>
  <%- include('includes/footer.ejs'); %>
  <%- include('includes/scripts.ejs'); %>
</body> 
```

## Resources
EJS. (z.d.). EJS getting started guide. Geraadpleegd op 14 mei 2020, van https://ejs.co/#install

stackoverflow, & Hulha, r. (2011, 23 maart). Why isn’t express-js setting the Content-Type header? 
Geraadpleegd op 14 mei 2020, van https://stackoverflow.com/questions/5400761/why-isnt-express-js-setting-the-content-type-header

Express. (2017?). Express routing. Geraadpleegd op 14 mei 2020, van https://expressjs.com/en/guide/routing.html

Hulha, R. (2014, 9 april). Loop through JSON in EJS. Geraadpleegd op 15 mei 2020, van https://stackoverflow.com/questions/22952044/loop-through-json-in-ejs

De Vries, D. (2020). Cmda-bt/be-course-19-20 example exrpess server [Example express server]. Geraadpleegd van https://github.com/cmda-bt/be-course-19-20/tree/master/examples/express-server