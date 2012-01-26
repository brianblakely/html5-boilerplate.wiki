# Usage

Creating a site or app with HTML5 Boilerplate usually involves the following, once it has been [[cloned or downloaded|install]].

1. * Set up the basic structure of the site.
2. Add some content, style, and functionality.
3. Run your site locally to see how it looks.
4. (Run the build script to optimise your site).
5. Deploy your site.


### HTML
* If you are using templates, you may have to integrate it within that templating system. 
* Link to the full URLs for CSS and JS files, especially if you are using templates and the paths have sub-directories like "/omg/awes/index.php"
* Edit the Google Analytics snippet at the bottom with the analytics ID for your project (i.e. replace 'UA-XXXXX-X' with yours).  
* If you are creating only static pages, then duplicate index.html as many times as you want (after you have adjusted it to your satisfaction), and then add your markup for each page. 

### CSS
* Put all the styles you need in your project within the style.css file, right after the comment line that begins with 'Primary Styles'. 

###JS
* Consider rolling the JavaScript for all the plugins you use into the plugins.js file within js/plugins.js folder. 
* If you are using a third-party JavaScript library (e.g. for your shopping cart system, events), consider putting those files under 'mylibs' folder.
* Use script.js to put any script you use to invoke plugins or third-party tools. This way, it will be cached and does not need to be added to the page load. 
