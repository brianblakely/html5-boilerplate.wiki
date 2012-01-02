# Make your H5BP-project better #
Here are some useful advices how you can make your project with HTML5 Boilerplate even better. We don't want to include them as they do not fit for everyone and are more like an addition.

## JS ##
* Use a script loader like [yepnope.js](http://github.com/SlexAxton/yepnope.js) in combo with your [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills) to bring the future to all browsers.
 - yepnope.js is already part of Modernizr. So you can use it right away.
* [Tell your users to Enable JavaScript](https://github.com/h5bp/html5-boilerplate/issues/115/#issuecomment-439219) (maybe with a link to [enable-javascript.com](http://enable-javascript.com/))
* [Simulate link printing in IE with JS](http://beckelman.net/post/2009/02/16/Use-jQuery-to-Show-a-Linke28099s-Address-After-its-Text-When-Printing-In-IE6-and-IE7.aspx)
* Kick off your page-specific javascript [based on your markup](http://paulirish.com/2009/markup-based-unobtrusive-comprehensive-dom-ready-execution/).


## CSS ##
* Consider [CSS3please.com](http://css3please.com) to assist in writing CSS3
* Use [css3pie.com](http://css3pie.com/) as a CSS3 polyfill
* Read some [CSS Spriting tips](http://blog.mozilla.com/webdev/2009/03/27/css-spriting-tips) or use [Lemonade](http://www.hagenburger.net/BLOG/Lemonade-CSS-Sprites-for-Sass-Compass.html) if you are using [Sass](http://sass-lang.com)
* [Color considerations for printing](http://www.merttol.com/articles/css/too-light-for-print.html)
* Using border-radius with a border in Webkit? Try [-webkit-background-clip](http://tumble.sneak.co.nz/post/928998513/fixing-the-background-bleed) to fix the bleed.
* Write [efficient CSS](http://css-tricks.com/efficiently-rendering-css/) for optimum browser performance.
* Know your available [browser CSS hacks](http://paulirish.com/2009/browser-specific-css-hacks).

* Gecko-based browsers (Firefox, Flock) have a [outline bug on buttons](https://github.com/h5bp/html5-boilerplate/issues/94)([demo](http://jsfiddle.net/4U3yw/show/)). The solution is to add:
  `button:focus { outline-width:1px; outline-style:dotted; } button::-moz-focus-inner { padding:0; border:0; }` 
(Thanks [Ivannikolic](http://github.com/ivannikolic))
* [Fieldset nested in a list item bug in Firefox](http://snook.ca/archives/html_and_css/fieldset-nested-list-item-bug) - description, test case and fix.
* Style input placeholders with [vendor-prefixed extensions](http://stackoverflow.com/questions/2610497/change-an-inputs-html5-placeholder-color-with-css)
* If `hr` has a width, make sure you have `text-align: left` also set for consistent rendering across all browsers. IE8 renders the `hr` in the center while others align it to the left. (see [#297](https://github.com/h5bp/html5-boilerplate/issues/297))
* Consider less visually intese colors for text selection when the [window is inactive](http://css-tricks.com/window-inactive-styling/).
* If you're building a web app you may want [native style momentum scrolling in iOS5](http://johanbrook.com/browsers/native-momentum-scrolling-ios-5/) using `-webkit-overflow-scrolling: touch`.
* Using `text-decoration: underline;` for anchors cause some issues specially for languages that have dots under some letters. Use `border-bottom: 1px solid currentcolor;` in such cases. Note: consider that `text-shadow` does not effect borders.
* You can add `hyphen` to hyphenate your text, [read more here](http://drublic.de/blog/css3-auto-hyphenation-for-text-elements/)
* Consider [not setting :hover states for touch devices](https://gist.github.com/1275792)


## HTML ##
* Use [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills)
* Learn HTML5 elements better: [HTML5 Doctor Glossary](http://html5doctor.com/element-index/) and [Dive Into HTML5 : semantic elements](http://diveintohtml5.info/semantics.html#new-elements)
* You can use the [body element as a wrapper](http://camendesign.com/code/developpeurs_sans_frontieres), so you don't need to use a div#container.

* Use `rel="prefetch"` for [documents to pre-fetch](http://www.stevesouders.com/blog/2010/02/15/browser-performance-wishlist/#link_prefetch).
*  Use [Microformats](http://microformats.org/wiki/Main_Page) (via [microdata](http://microformats.org/wiki/microdata)) for optimum search results [visibility](http://googlewebmastercentral.blogspot.com/2009/05/introducing-rich-snippets.html)


### Head ###
* [More `meta` tag tracks for your `<head>`](http://gist.github.com/581868)
* if you're a photo gallery site you might want this for ie6 to not show that stupid thing on &lt;img> tags:

    `<!--[if IE]><meta http-equiv="imagetoolbar" content="no" /><![endif]-->`

* To remove gloss from iPhone home screen rel value should be "apple-touch-icon-precomposed"
* [How to make Android recognize Apple Touch Icons](http://www.ravelrumba.com/blog/android-apple-touch-icon/)
* Use the [favicon PSD template](http://drublic.de/blog/html5-boilerplate-favicons-psd-template/) to generate all of the touch icons
* Read more on [[DNS-Prefetching]]
* Use `table-layout: fixed` to make [large tables render faster](http://eriwen.com/css/use-the-table-layout-css-property-to-speed-up-table-rendering/)


## .htaccess ##
* If you can, implement raw DEFLATE compression instead of GZIP; DEFLATE is faster and always results in a smaller output. [Deflate compression browser compatibility and advantages over GZIP](http://stackoverflow.com/questions/1574168/deflate-compression-browser-compatibility-and-advantages-over-gzip). (Note: Apache's `mod_deflate` outputs GZIP)
* Using trailing-slash-redirects [[Proper usage of trailing slash redirects]]
* Avoid development/stage websites "leaking" into SERPs (search engine results page) by [implementing X-Robots-tag headers](https://github.com/h5bp/html5-boilerplate/issues/804)
* If you aren't using a <em>CMS/Blogging System</em>(i.e. Drupal, Wordpress etc.) then why not create a <strong>custom rewrite rule</strong> to strip your directory files of their extensions. This allows users to be directed by name rather then having to add the file extension within the URL address in complete SUPER SEXY HTML5 Boilerplate fashion.<br /> 
<a rel="external" href="http://httpd.apache.org/docs/2.2/rewrite">Apache Project URL Rewrite Documentation</a><br />
<a rel="external" href="http://blog.grayghostvisuals.com/apache-server/file-extension-rewrite-apache">Apache Server URL Rewrite Tutorial</a>


## Misc ##
* Use Google's recommendations for SEO: [the Google SEO Starter Guide](http://googlewebmastercentral.blogspot.com/2008/11/googles-seo-starter-guide.html)
* Dig into the new [link relations](http://blog.whatwg.org/the-road-to-html-5-link-relations)

* Consider some opinionated [web do's and web dont's](http://webdosanddonts.com/)
* Get your team hooked using the same [front-end coding standards and best practices](http://molecularvoices.molecular.com/standards/).
* What should a developer know before building a public web site? [Stackoverflow](http://stackoverflow.com/questions/72394/what-should-a-developer-know-before-building-a-public-web-site) great summaries.
* Read more on [[Common-Analytics-Augments]]
* Screen readers currently have less-than-stellar support for HTML5 but the JS script [accessifyhtml5.js](https://github.com/yatil/accessifyhtml5.js) can help increase accessibility by adding ARIA roles to HTML5 elements

### Using a mobile-first approach
Consider setting your base styles and mobile-friendly less-image-heavy styles first, and [use media queries to set the more intensive desktop friendly styles](https://github.com/h5bp/html5-boilerplate/issues/166). Our 2.0 release includes [respond.js](https://github.com/scottjehl/Respond) within the modernizr.js and enables all media-queries to work in IE6, 7 and 8.
