* Use a script loader like [[yepnope.js |http://github.com/SlexAxton/yepnope.js]] in combo with your  [[HTML5 polyfills |http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills]] to bring the future to all browsers.
* Consider [[CSS3please.com|http://css3please.com]] to assist in writing CSS3
* [[css3pie.com|http://css3pie.com/]] and all the other [[HTML5 polyfills |http://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills]]
* Learn HTML5 elements better: [[HTML5 Doctor Glossary |http://html5doctor.com/glossary/]] and [[Dive Into HTML5 : semantic elements|http://diveintohtml5.org/semantics.html#new-elements]]
* [[More `meta` tag tracks for your `&lt;head>` |http://gist.github.com/581868]]
* if you're a photo gallery site you might want this for ie6 to not show that stupid thing on <img> tags:

    `<!--[if IE]><meta http-equiv="imagetoolbar" content="no" /><![endif]-->`

* Read some [[CSS Spriting tips | http://blog.mozilla.com/webdev/2009/03/27/css-spriting-tips]] or you could use [[Lemonade|http://www.hagenburger.net/BLOG/Lemonade-CSS-Sprites-for-Sass-Compass.html]] if you are using [[Sass|http://sass-lang.com]].
* [[Tell your users to Enable JavaScript | http://github.com/paulirish/html5-boilerplate/issues/closed#issue/115/comment/439219]]
* [[Color considerations for printing | http://www.merttol.com/articles/css/too-light-for-print.html]]
* Use Google's recommendations for SEO: [[the Google SEO Starter Guide |http://googlewebmastercentral.blogspot.com/2008/11/googles-seo-starter-guide.html]]
* Dig into the new [[link relations|http://blog.whatwg.org/the-road-to-html-5-link-relations]]
* Consider some opinionated [[web do's and web dont's |http://webdosanddonts.com/]]
* To remove gloss from iPhone home screen rel value should be "apple-touch-icon-precomposed"
* [[Simulate link printing in IE with JS |http://beckelman.net/post/2009/02/16/Use-jQuery-to-Show-a-Linke28099s-Address-After-its-Text-When-Printing-In-IE6-and-IE7.aspx]]
 * Use <code>rel="prefetch"</code> for <a href="http://www.stevesouders.com/blog/2010/02/15/browser-performance-wishlist/#link_prefetch">documents to pre-fetch</a>.
 * Using border-radius with a border in Webkit? Try <a href="http://tumble.sneak.co.nz/post/928998513/fixing-the-background-bleed">-webkit-background-clip</a> to fix the bleed.
 * Write <a href="http://css-tricks.com/efficiently-rendering-css/">efficient CSS</a> for optimum browser performance.
 * Kick off your page-specific javascript <a href="http://paulirish.com/2009/markup-based-unobtrusive-comprehensive-dom-ready-execution/">based on your markup</a>.
 * Know your available <a href="http://paulirish.com/2009/browser-specific-css-hacks/">browser CSS hacks</a>.
 * Get your team hooked using the same <a href="http://molecularvoices.molecular.com/standards/">front-end coding standards and best practices.</a>
 * Use <a href="http://microformats.org/wiki/Main_Page">Microformats</a> (via <a href="http://microformats.org/wiki/microdata">microdata</a>) for optimum search results <a href="http://googlewebmastercentral.blogspot.com/2009/05/introducing-rich-snippets.html">visibility</a>.
 * You can use the <a href="http://camendesign.com/code/developpeurs_sans_frontieres">body element as a wrapper</a>, so you need not use a div#container.
* [[How to make Android recognize Apple Touch Icons|http://www.ravelrumba.com/blog/android-apple-touch-icon/]]
* Gecko-based browsers (Firefox, Flock) have a [[outline bug on buttons|https://github.com/paulirish/html5-boilerplate/issues/issue/94]]([[demo|http://jsfiddle.net/4U3yw/show/]]). The solution is to add:
  `button:focus { outline-width:1px; outline-style:dotted; } button::-moz-focus-inner { padding:0; border:0; }` 
(Thanks [[Ivannikolic|http://github.com/ivannikolic]])
*  Use <a href="http://microformats.org/wiki/Main_Page">Microformats</a> (via <a href="http://microformats.org/wiki/microdata">microdata</a>) for optimum search results <a href="http://googlewebmastercentral.blogspot.com/2009/05/introducing-rich-snippets.html">visibility</a>
* [[Stackoverflow: What should a developer know before building a public web site?|http://stackoverflow.com/questions/72394/what-should-a-developer-know-before-building-a-public-web-site]] great summaries.
* If you can, implement raw DEFLATE compression instead of GZIP; DEFLATE is faster and always results in a smaller output. [[Stackoverflow: Deflate compression browser compatibility and advantages over GZIP|http://stackoverflow.com/questions/1574168/deflate-compression-browser-compatibility-and-advantages-over-gzip]]. (Note: Apache's `mod_deflate` outputs GZIP)


## Right to left layout?
In general, HTML5 Boilerplate is pretty agnostic when it comes to LTR and RTL but there are three places you want to consider

1. <code>ul, ol { margin-left: 1.8em; }</code> this is the only case that is problematic, should either have a comented line below noting that for right-to-left designs this should be margin-right. or, make ol,ul a special case and not reset their margin.

2. <code>pre { 
  padding: 15px;   ...
}</code>
should also have <code>direction:ltr</code>. Code is 99.9% of the time LTR, no reason to make this a special RTL css line.

3. <code>.ie6 legend, .ie7 legend { margin-left: -7px; }</code>, again, margin-right is needed for RTL pages. Can we just add margin-right:-7px? will it break anything if both margins where negative for the general case? legend is an un-stylable tag anyway.

## Internet Explorer 6 Alternative Transparency Solutions

Boilerplate is currently equipped with dd_belatedPNG by default which allows developers to quickly apply transparency for PNGs in Internet Explorer 6. That said, it is a VML approach and if you were to build an application that had hundreds of images, the amount of processing for IE6 may become a performance bottleneck. Below are a few alternative solutions for achieving transparency for your PNGs in Internet Explorer 6: 

### Scope the selector in dd_belatedPNG()
### Use pngquant to transform PNG
### Edit the BKGD attribute in the PNG

By using [TweakPNG](http://entropymine.com/jason/tweakpng/) you are able to edit the BKGD attribute of a png. By default, when viewing a transparent PNG in IE6, you will see a grey-blue background. With TweakPNG, you're able to control that colour. Only in some situations where the PNG is on a solid background will this solution be viable. The benfits of using this approach IE6 won't have the nasty grey-blue background anymore and you can keep the PNG at 32-bit. The downside to this approach is having to resave the PNG using TweakPNG -- this could be a maintenance nightmare if there are frequent changes in your images.