# Extend and customise HTML5 Boilerplate

Here is some useful advice for how you can make your project with HTML5 Boilerplate even better. We don't want to include it as it does not fit for everyone and is more like an addition.


## HTML

* Use [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills)

* You can use the [body element as a wrapper](http://camendesign.com/code/developpeurs_sans_frontieres), so you don't need to use a div#container.

* Use `rel="prefetch"` for [documents to pre-fetch](http://www.stevesouders.com/blog/2010/02/15/browser-performance-wishlist/#link_prefetch).

* Use [Microformats](http://microformats.org/wiki/Main_Page) (via [microdata](http://microformats.org/wiki/microdata)) for optimum search results [visibility](http://googlewebmastercentral.blogspot.com/2009/05/introducing-rich-snippets.html)

* Read about [[HTML `head` options|html-head]] (also see <http://gist.github.com/581868>)

* Use the [favicon PSD template](http://drublic.de/blog/html5-boilerplate-favicons-psd-template/) to generate all of the touch icons

* Read more on [[DNS-Prefetching|DNS-prefetching]]

* Add [[offline support|offline]] with new HTML5 features.

* [[Internationalization tips|internationalization]]


## CSS

* Use `table-layout: fixed` to make [large tables render faster](http://eriwen.com/css/use-the-table-layout-css-property-to-speed-up-table-rendering/)

* Consider [CSS3please.com](http://css3please.com) to assist in writing CSS3

* Read some [CSS Spriting tips](http://blog.mozilla.com/webdev/2009/03/27/css-spriting-tips) or use [Lemonade](http://www.hagenburger.net/BLOG/Lemonade-CSS-Sprites-for-Sass-Compass.html) if you are using [Sass](http://sass-lang.com)

* If you're building a web app you may want [native style momentum scrolling in iOS5](http://johanbrook.com/browsers/native-momentum-scrolling-ios-5/) using `-webkit-overflow-scrolling: touch`.

* You can add `hyphen` to hyphenate your text, [read more here](http://drublic.de/blog/css3-auto-hyphenation-for-text-elements/)

* [Enabling ligatures](http://blog.fontdeck.com/post/15777165734/opentype-1) with `font-variant-ligatures: common-ligatures` (must be vendor-prefixed) improves readability. This might cause characters to disappear in Firefox while using custom fonts where ligatures are not available. A [test-case is available on dabblet](http://dabblet.com/gist/2324057). Please read the [full discussion](https://github.com/h5bp/html5-boilerplate/issues/928).

### CSS pre-processors

_insert articles on getting started with pre-processors_


## JS

* Use a script loader like [yepnope.js](http://github.com/SlexAxton/yepnope.js) in combo with your [HTML5 polyfills](http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills) to bring the future to all browsers. `yepnope.js` is already part of Modernizr (included in HTML5 Boilerplate by default). So you can use it right away.

* [Tell your users to Enable JavaScript](https://github.com/h5bp/html5-boilerplate/issues/115/#issuecomment-439219) (maybe with a link to [enable-javascript.com](http://enable-javascript.com/))

* [Simulate link printing in IE with JS](http://beckelman.net/2009/02/16/use-jquery-to-show-a-links-address-after-its-text-when-printing-in-ie6-and-ie7/)

* Kick off your page-specific javascript [based on your markup](http://paulirish.com/2009/markup-based-unobtrusive-comprehensive-dom-ready-execution/).

 
## .htaccess

* If you can, implement raw DEFLATE compression instead of GZIP; DEFLATE is faster and always results in a smaller output. [Deflate compression browser compatibility and advantages over GZIP](http://stackoverflow.com/questions/1574168/deflate-compression-browser-compatibility-and-advantages-over-gzip). (Note: Apache's `mod_deflate` outputs GZIP)

* Use trailing-slash redirects [[trailing slash redirects|trailing-slash-redirects]]

* Avoid development/stage websites "leaking" into SERPs (search engine results page) by [implementing X-Robots-tag headers](https://github.com/h5bp/html5-boilerplate/issues/804)

* If you aren't using a <em>CMS/Blogging System</em>(i.e. Drupal, Wordpress etc.) then why not create a <strong>custom rewrite rule</strong> to strip your directory files of their extensions. This allows users to be directed by name rather then having to add the file extension within the URL address in complete SUPER SEXY HTML5 Boilerplate fashion. <a rel="external" href="http://httpd.apache.org/docs/2.2/rewrite">Apache Project URL Rewrite Documentation</a>, <a rel="external" href="http://blog.grayghostvisuals.com/apache-server/file-extension-rewrite-apache">Apache Server URL Rewrite Tutorial</a>


## Experimental

* [[combine css media queries with js screen size detection?|https://github.com/h5bp/html5-boilerplate/issues/#issue/66]] or add a bunch of targeted [[hardboiled media queries|http://stuffandnonsense.co.uk/content/dl/2010/09/30/hardboiledmediaqueries.0.9.css]]

* [[aural stylesheet|https://github.com/h5bp/html5-boilerplate/issues#issue/80]]

* [[cache manifest|https://github.com/h5bp/html5-boilerplate/issues/#issue/81]]

* [[iOS startup image|https://github.com/h5bp/html5-boilerplate/issues/#issue/159]]

* move the .htaccess directives into the vhost config for slightly better apache performance
  * [issue with the www redirect](https://github.com/h5bp/html5-boilerplate/issues#issue/226) was found with this, however.


## Misc

* Use Google's recommendations for SEO: [the Google SEO Starter Guide](http://googlewebmastercentral.blogspot.com/2008/11/googles-seo-starter-guide.html)

* Dig into the new [link relations](http://blog.whatwg.org/the-road-to-html-5-link-relations)

* [[Google Analytics augments|ga-augments]]

* Screen readers currently have less-than-stellar support for HTML5 but the JS script [accessifyhtml5.js](https://github.com/yatil/accessifyhtml5.js) can help increase accessibility by adding ARIA roles to HTML5 elements

### Using a mobile-first approach

Consider setting your base styles and mobile-friendly, less-image-heavy styles first. [Use media queries to set the more intensive desktop friendly styles](https://github.com/h5bp/html5-boilerplate/issues/166). Our 2.0 release included [Respond.js](https://github.com/scottjehl/Respond) within the Modernizr.js to polyfill certain CSS3 Media Queries in IE6, 7 and 8.