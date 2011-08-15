* Use a script loader like [yepnope.js](http://github.com/SlexAxton/yepnope.js) in combo with your  [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills) to bring the future to all browsers.
* Consider [CSS3please.com](http://css3please.com) to assist in writing CSS3
* [css3pie.com](http://css3pie.com/) and all the other [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills)
* Learn HTML5 elements better: [HTML5 Doctor Glossary](http://html5doctor.com/element-index/) and [Dive Into HTML5 : semantic elements](http://diveintohtml5.org/semantics.html#new-elements)
* [More `meta` tag tracks for your `<head>`](http://gist.github.com/581868)
* if you're a photo gallery site you might want this for ie6 to not show that stupid thing on &lt;img> tags:

    `<!--[if IE]><meta http-equiv="imagetoolbar" content="no" /><![endif]-->`

* Read some [CSS Spriting tips](http://blog.mozilla.com/webdev/2009/03/27/css-spriting-tips) or you could use [Lemonade](http://www.hagenburger.net/BLOG/Lemonade-CSS-Sprites-for-Sass-Compass.html) if you are using [Sass](http://sass-lang.com).
* [Tell your users to Enable JavaScript](http://github.com/paulirish/html5-boilerplate/issues/closed#issue/115/comment/439219)
* [Color considerations for printing](http://www.merttol.com/articles/css/too-light-for-print.html)
* Use Google's recommendations for SEO: [the Google SEO Starter Guide](http://googlewebmastercentral.blogspot.com/2008/11/googles-seo-starter-guide.html)
* Dig into the new [link relations](http://blog.whatwg.org/the-road-to-html-5-link-relations)
* Consider some opinionated [web do's and web dont's](http://webdosanddonts.com/)
* To remove gloss from iPhone home screen rel value should be "apple-touch-icon-precomposed"
* [Simulate link printing in IE with JS](http://beckelman.net/post/2009/02/16/Use-jQuery-to-Show-a-Linke28099s-Address-After-its-Text-When-Printing-In-IE6-and-IE7.aspx)
* Use <code>rel="prefetch"</code> for <a href="http://www.stevesouders.com/blog/2010/02/15/browser-performance-wishlist/#link_prefetch">documents to pre-fetch</a>.
* Using border-radius with a border in Webkit? Try <a href="http://tumble.sneak.co.nz/post/928998513/fixing-the-background-bleed">-webkit-background-clip</a> to fix the bleed.
* Write <a href="http://css-tricks.com/efficiently-rendering-css/">efficient CSS</a> for optimum browser performance.
* Kick off your page-specific javascript <a href="http://paulirish.com/2009/markup-based-unobtrusive-comprehensive-dom-ready-execution/">based on your markup</a>.
* Know your available <a href="http://paulirish.com/2009/browser-specific-css-hacks/">browser CSS hacks</a>.
* Get your team hooked using the same <a href="http://molecularvoices.molecular.com/standards/">front-end coding standards and best practices.</a>
* You can use the <a href="http://camendesign.com/code/developpeurs_sans_frontieres">body element as a wrapper</a>, so you need not use a div#container.
* [How to make Android recognize Apple Touch Icons](http://www.ravelrumba.com/blog/android-apple-touch-icon/)
* Gecko-based browsers (Firefox, Flock) have a [outline bug on buttons](https://github.com/paulirish/html5-boilerplate/issues/issue/94)([demo](http://jsfiddle.net/4U3yw/show/)). The solution is to add:
  `button:focus { outline-width:1px; outline-style:dotted; } button::-moz-focus-inner { padding:0; border:0; }` 
(Thanks [Ivannikolic](http://github.com/ivannikolic))
*  Use <a href="http://microformats.org/wiki/Main_Page">Microformats</a> (via <a href="http://microformats.org/wiki/microdata">microdata</a>) for optimum search results <a href="http://googlewebmastercentral.blogspot.com/2009/05/introducing-rich-snippets.html">visibility</a>
* [Stackoverflow: What should a developer know before building a public web site?](http://stackoverflow.com/questions/72394/what-should-a-developer-know-before-building-a-public-web-site) great summaries.
* If you can, implement raw DEFLATE compression instead of GZIP; DEFLATE is faster and always results in a smaller output. [Stackoverflow: Deflate compression browser compatibility and advantages over GZIP](http://stackoverflow.com/questions/1574168/deflate-compression-browser-compatibility-and-advantages-over-gzip). (Note: Apache's `mod_deflate` outputs GZIP)
* Use `table-layout: fixed` to make [large tables render faster](http://eriwen.com/css/use-the-table-layout-css-property-to-speed-up-table-rendering/)
* [Fieldset nested in a list item bug in Firefox](http://snook.ca/archives/html_and_css/fieldset-nested-list-item-bug) - description, test case and fix.
* Style input placeholders with [vendor-prefixed extensions](http://stackoverflow.com/questions/2610497/change-an-inputs-html5-placeholder-color-with-css)
* If `hr` has a width, make sure you have text-align: left also set for consistent rendering across all browsers. IE8- render the `hr` in the center while others align it to the left.  (see [#297](https://github.com/paulirish/html5-boilerplate/issues#issue/297))
* Consider less visually intese colors for text selection when the [window is inactive](http://css-tricks.com/window-inactive-styling/).
* Using trailing-slash-redirects in your htaccess <a href="https://github.com/paulirish/html5-boilerplate/wiki/Proper-usage-of-trailing-slash-redirects">Proper usage of trailing slash redirects</a>
* If you're building a web app you may want [[native style momentum scrolling in iOS5|http://johanbrook.com/browsers/native-momentum-scrolling-ios-5/]] using `-webkit-overflow-scrolling: touch`
* Screen readers currently have less-than-stellar support for HTML5 but the JS script [accessifyhtml5.js](https://github.com/yatil/accessifyhtml5.js) can help increase accessibility by adding ARIA roles to HTML5 elements
* Using `text-decoration: underline;` for anchors cause some issues specially for languages that have dots under some letters. Use `border-bottom: 1px solid currentcolor;` in such cases. Note: consider that `text-shadow` does not effect borders.

### Using a mobile-first approach
Consider setting your base styles and mobile-friendly less-image-heavy styles first, and [use media queries to set the more intensive desktop friendly styles](https://github.com/paulirish/html5-boilerplate/issues#issue/166). Our 2.0 release includes [respond.js](https://github.com/scottjehl/Respond) within the modernizr js and enables all media-queries to work in IE6,7,8.

### DNS-Prefetching 
Read more on [DNS-Prefetching](https://github.com/paulirish/html5-boilerplate/wiki/DNS-Prefetching)

### Common analytics augments
Read more on [Common-Analytics-Augments](https://github.com/paulirish/html5-boilerplate/wiki/Common-Analytics-Augments)