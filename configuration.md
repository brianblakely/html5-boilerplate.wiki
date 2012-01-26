# Configuration

* Initializr configuration
* Twitter Bootstrap integration
* H5BP UI integration

## Using another JavaScript Framework
HTML5Boilerplate is pretty framework agnostic, but includes jQuery because it is a popular library that fits the needs of most people. If you intend to use another library, [look in the FAQs](https://github.com/h5bp/html5-boilerplate/wiki/FAQs). If you would like to use frameworks in addition to jQuery, consider including them in plugins.js. 

## We like to split our CSS

* Just note that every extra resource you add to style your page, it takes longer to load it.

* Make sure you move the rules following these "/\* Primary Styles \n Author: \*/ into your new stylesheet. Media Queries always need to be after your styles and cannot be defined before your styles. 

* If you would like to update your Boilerplate CSS to a new version, remember to update your own stylesheet for any changes in the rules for media queries.

* Make sure you call the default stylesheet first before calling your new stylesheet.

## I don't want all this server settings, just the markup and CSS please.

Just use the following files in your project:

* index.html
* css folder. 
* js folder

### Server Side Configurations

You could host your files on Apache, IIS, nginx, or lighttpd servers. You can also host on other obscure servers, but Boilerplate has server side goodies only for these. The following shows which needs to be used for what server:
 
* .htaccess - Apache 
* web.config - IIS
* nginx.conf & mime.types - nginx  
* lighttpd.conf - lighttpd

If you actually know what goes within each of these files, consider going through the file you need and verifying it does all you require it to. 

### Other Janitorial Tasks

* You would want to update favicon.ico to point to the favicon you want, instead of the boilerplate one (a star within a dark green circle). 
* You might also want to update the apple-touch-icon.png with the same. 
* Edit the 404.html to add some professional touch.
* There might be pages that you want to hide from search engines, add them to robots.txt

### Articles on getting started with HTML5 Boilerplate

* Dan Wahlin has a nice article on [how to get started with HTML5 Boilerplate](http://weblogs.asp.net/dwahlin/archive/2011/06/05/getting-started-using-html5-boilerplate.aspx), including some explanation of the QUnit tests
