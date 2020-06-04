## Packages
Packages make coding easier. Why struggle typing code while someone else has already done it.
You can search for packages for specific goals that help you in your code.  

#### An example
An example of this is the package "Path". Before I got to know this package my code was prone to error and a lot longer. 
   
##### The user case is this:  
I have a registration form and also want a user to upload an image. For admitting a form I use the package body-parser which lets me store values from a (registration)form into a database. Using the package Multer, I also am able to upload files. These files are stored without an extension name. Using the package Path I can now also access the extension name of the file instead of looking for it myself.

This code example is before using Path:
``` 
filename: function (req, file, cb) {
    console.log(file.mimetype);
    if (file.mimetype === "image/png") {
      // checks the mimetype
      cb(null, Date.now() + ".png"); //Appending .png
    } else if (file.mimetype === "image/jpg") {
      // checks the mimetype
      cb(null, Date.now() + ".jpg"); //Appending .jpg
    } else if (file.mimetype === "image/jpeg") {
      // checks the mimetype
      cb(null, Date.now() + ".jpeg"); //Appending .jpeg
    }
``` 

This code example is after using Path:
```   
filename: function (req, file, cb) {
    cb(null, file.fieldname + '-' + Date.now() + path.extname(file.originalname))
  }
``` 
You can see how the package "Path" made my code a lot cleaner and less prone to errors.

#### The packages I used in my Friendship app

- [body-parser](https://www.npmjs.com/package/body-parser) (Helps with extracting data from forms)
- [camelcase](https://www.npmjs.com/package/camelcase) (This helps me to set names following the CamelCase method)
- [dotenv](https://www.npmjs.com/package/dotenv) (This helps me access the super secret .env file)
- [ejs](https://www.npmjs.com/package/ejs) (My favorite templating engine)
- [express](https://www.npmjs.com/package/express) (Helps with writing servers)
- [express-session](https://www.npmjs.com/package/express-session) (Helps me create sessions)
- [mongodb](https://www.npmjs.com/package/mongodb) (This is my Database of choice)
- [multer](https://www.npmjs.com/package/multer) (Helps uploading files via form)
- [path](https://www.npmjs.com/package/path) (Helps me access the path of files)
- [slug](https://www.npmjs.com/package/slug) (Makes sure no code gets passed in my forms)

#### I also used the following packages while coding:
These are the packages I have installed as Dev dependencies.

- [eslint](https://www.npmjs.com/package/eslint) (My personal teacher on coding)
- [nodemon](https://www.npmjs.com/package/nodemon) (Starts my server every time I save my index file)
- [prettier](https://www.npmjs.com/package/prettier) (Makes my code look professional and pretty!)

