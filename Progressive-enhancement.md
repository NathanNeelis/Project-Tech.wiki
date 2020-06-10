This wiki about progressive enhancement excists out of 2 topics:
* [Research](https://github.com/NathanNeelis/Project-Tech/wiki/Progressive-enhancement#Research)
* [Code plan](https://github.com/NathanNeelis/Project-Tech/wiki/Progressive-enhancement#code-plan)


# Research

**So reading about Progressive Enhancement (PE), I found a very clear explanation from Christian Heilman in 2012. He compares PE wit an escalator and elevators.
So basically what he says is:**
> **"Progressive enhancement is like an escalator. If it stops working you can still use it because it have just become stairs. While if an elevator stops working, its just useless."**

Not everybody has the latest technology, and like a person on the airport can have different reasons for using the technology. A person on an airport can use the horizontal walkway because he's got a lot of luggage and maybe even is tired. Thats the same for browsers. Not everyone has a shiny new computer with the best internet speed that is available. But it does make sense for them to be able to use the internet to complete their goals without having issues.

## What is Progressive Enhancement?
Progressive Enhancement (PE) is a strategy for web design that puts his focus on the core web page content. After that, it enhances/adds more technical layers and features to the content as the user his browser/internet allows. 

> In short: It lets everyone use the website no matter how old your browser is or how slow your internet may be.

### Core principles of Progressive Enhancement:
* Basic content should always be accessible to all web browsers
* Basic functionality should be accessible to all web browsers
* Sparse, semantic markup contains all content
* Enhanced layout is provided by externally linked CSS
* Enhanced behavior is provided by externally linked JavaScript
* Users Web browsers preferences are respected

### Our Goal:
Providing a basic feature, stability across all browsers and devices, and a seamless experience to the user before introducing complexity.

### Some PE examples:

#### Web fonts:
Use a system font as a back-up, so when a user has slow internet he can start reading in system fonts and when his internet connection is up for it, load the web fonts.

#### Initial HTML
Load the HTML content first before you start loading scripts.
When you rely on scripts it can result in a blank page or an error.

#### Feature Check
Always check if your feature works before using it in your JavaScript.

## Why use progressive enhancement?
Because you use very basic web technology before adding more complex features you have a very strong foundation.
Once you are convinced that your core experience is working without heavily relying on network speed, browser, and devices you can start adding complex features.


## Cutting the mustard
This is the name for a progressive enhancement technique where we develop a very basic experience for the website that uses HTML and only very basic CSS. It does not use JavaScript. 
By using feature detection we can show this basic version to prehistoric browsers that don't make the cut.

When a browser does make the cut also the javascript gets added in the mix and the class "enhanced" will be added to the HTML tag. By doing that also the enhanced CSS will be added. The JS will be loaded accordingly.


## How to start
> Progressive enhancement means that the website can be used by everyone. So that means that the website also works without JavaScript.

Start from a baseline that is accessible for everyone. After that you start adding on, progressively enhancing, to include more functionality for the browser that can support more features.


# Code plan
### Just plain HTML
So because I am building this application like a cake, I started with the basic HTML layer before adding CSS and Javascript. Be aware, pages like this are purely functional and semantic. Image this: People that have very low visibility or are blind might even experience a website in this form. Below here are some images of the key pages with just HTML coding. You will see that the feature still works but isn't as beautiful as should with css and javascript.

![html only](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/PE/PE_HTML-only.jpg)

### Adding CSS in the mix
So the second layer of the cake is making the website beautiful so that users actually experience some sort of user experience visiting my application.  
  
![html and css](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/PE/PE_HTML-CSS-complete.jpg)

### Adding the javascript layer
So to top of our cake to make it the best cake ever I am adding some javascript to the application.  
The javascript is still a working progress but in the example below, it checks if my javascript file is loaded. If not it shows the basic CSS version, but if it is loaded the upload file button gets styled. If you now upload a file you will see in the same button which file you are trying to upload.  
This gif has a 3 second rotation so be patient!  

![extra js](https://raw.githubusercontent.com/NathanNeelis/Project-Tech/master/Styleguide/PE/PE_plus_JS.gif)

## Resources
video2brain. (2012). Progressive Enhancement [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=U38dyJhpUnA  
  
Veroude, S. (2015, 18 mei). Ontwikkelen met progressive enhancement · Fronteers. Geraadpleegd op 7 mei 2020, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement  
  
Duby, P. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 7 mei 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/  
  
Heilmann, C. (2012, 16 februari). Progressive enhancement | Christian Heilmann. Geraadpleegd op 7 mei 2020, van http://christianheilmann.com/tag/progressive-enhancement/  