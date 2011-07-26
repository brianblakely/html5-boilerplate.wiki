# The CSS

### Reset Syles
* The Reset styles are based on Eric Meyer's reset styles [[updated for HTML5 elements by Rich Clark|http://html5doctor.com/html-5-reset-stylesheet/]].  
* Set `display: block` for HTML5 elements as browsers treat them as inline elements.
* quotes and block quotes require resetting twice as [[Safari does not support the "quotes" property|http://www.paulchaplin.com/blog/css-reset-and-quirky-quotes]].
* The anchor is reset separate from all other elements as it should not have `outline: 0`.
* `abbr[title], dfn[title]` does not specify a border color so it defaults to the text color it inherits (which would be `color` specified or inherited.

### Font Styles
* Uses [[Yahoo’s CSS Fonts|http://developer.yahoo.com/yui/3/cssfonts/]].
* Yahoo also has a font-reset for `table` element but it is already covered in Reset styles above, so it has been removed.
* Finding a font that does not alter radically in size across all browsers is a nightmare solved with `font-family: monospace, sans-serif;`

### Base Styles

* ` -ms-interpolation-mode: bicubic;` does much better image resizing on IE. It is on by default in IE8 and is not implemented in IE6, so we only need it on IE7. Firefox has a similar style `image-rendering:optimizeQuality;` but it is a default, so we don't need to include it in the styles.
*  Because of the reset, all headings do not have `font-weight: bold` on, so we define it here.
* IE removes a scrollbar area if, the page is smaller than the viewport height, so when you click into a page which is longer, it appears as though there is a pixel shift but only a scrollbar appears on the right. So, `overflow-y: scroll` forces it to display the scrollbar even on pages which are smaller than the viewport height.
* [[Remove the outlines for links when hovering or clicking|http://people.opera.com/patrickl/experiments/keyboard/test]]. Make it available only if it is tabbed into or gains keyboard focus. 
* Clean up the treatment of navigation `ul, li`s. No margin or list-like styling. We also have to double-force `list-style-image:none;` for IE6 and 7 because they don't zero it out after the first `list-style:none;` combo.
* Contents in `pre` scroll by default. `white-spacing` defined multiple times here are [[necessary|http://www.pathf.com/blogs/2008/05/formatting-quoted-code-in-blog-posts-css21-white-space-pre-wrap/]]. 
* IE [[renders a scrollbar on empty textarea|http://www.sitepoint.com/blogs/2010/08/20/ie-remove-textarea-scrollbars/]] fields, so `overflow: auto` removes that. 
* IE6 and IE7 render the `legend` element with some padding, so `margin-left: -7px;` reduces that space. 
* Radio and Checkboxes need to be aligned correctly with their labels. So, `vertical-align: text-bottom;` and the rest of the `vertical-align`s do that. 
* Webkit browsers add a 2px margin outside the chrome of form elements, so if you stack a label with an input or textarea, they are out of line (literally!), so use `margin: 0;` to reset the form elements. 
* A subtle `box-shadow` adds some zing to mark elements that are invalid (this works only for browsers that support the new form elements). The browsers that do not support box-shadow are given a slightly orange-white background. 
* Webkit provides a vendor-prefixed property to indicate if a link has been "tapped", so we use that for all anchor links: `-webkit-tap-highlight-color`
* [[IE stacks padding for buttons|http://www.viget.com/inspire/styling-the-button-element-in-internet-explorer/]], so adding `width: auto; overflow: visible;` fixes that. 
* `.ir` is a class you can add to any element you are applying image replacement to. Just be sure to use `background-image: url(pathtoimage.png);` for that specific element so that image replacement can occur.
* `.hidden` is to be used for hiding elements that you do not want to show both website users and screen readers. It could be an element that will be populated later with JavaScript or an element you will hide with JavaScript. Do not use this for SEO keyword stuffing. That is just not cool. 
* `.visuallyhidden` hides text from browsers but is available for screen readers. You can [[use this to hide text that are specific to screen readers that users should not see|http://adaptivethemes.com/using-css-clip-as-an-accessible-method-of-hiding-content]]. 
* Clearfix: If you have floated elements, you apply the `clearfix` class to the immediate parent container of the floated elements ([[More information here|http://www.paulrhayes.com/2010-08/useful-css-snippets/]]). The original clearfix solution fails in certain cases because of the ".", so it has been [[updated to output a single whitespace|http://blueprintcss.lighthouseapp.com/projects/15318/tickets/5-extra-margin-padding-bottom-of-page]]. Other people may have other approaches to clearfix--that's fine--all approaches are hacks though, and this one has proven its stability over many years. :) Also, if you're an overflow-based clearfix proponent, read [[this|http://www.impressivewebs.com/overflow-hidden-problem/]].


### Print Styles
* Print styles are inlined to [[reduce the number of page requests|http://www.phpied.com/delay-loading-your-print-css/ ]]. 
* We strip all background colors and change the font color to dark gray and remove text-shadow. This saves your printer's ass. 
* Anchors do not need colors to indicate they are linked. They are underlined to indicate so.
* Anchors and Abbreviations are expanded to indicate where users reading the printed page can refer to.
* But we do not want to show link text for image replaced elements (given that they are primarily images). 

#### Paged Media Styles
* Paged media is supported only in a [[few browsers|http://en.wikipedia.org/wiki/Comparison_of_layout_engines_%28Cascading_Style_Sheets%29#Grammar_and_rules]].
* Paged media support means browsers would know how to interpret instructions on breaking content into pages and on orphans/widows.
* We use `page-break-inside: avoid;` to prevent an image and table row from being split into two different pages, so use the same `page-break-inside: avoid;` for that as well.
* Headings should always appear with the text they are titles for. So, we ensure headings never appear in a different page than the text they describe by using `page-break-after: avoid;`.
* We also apply a default margin for the page specified in cm.
* We do not want [[orphans and widows|http://en.wikipedia.org/wiki/Widows_and_orphans]] to appear on pages you print. So, by defining `orphans: 3` and `widows: 3` you define the minimal number of words that every line should contain. 

### Media Queries
* You would typically want to use it for [[Responsive Web Design|http://www.alistapart.com/articles/responsive-web-design/]], if not, for smart phone design targeting.
* Most large smart phones offer two modes for rendering pages: landscape and portrait. You can apply custom styles for each display mode within `@media all and (orientation:portrait)` and `@media all and (orientation:landscape)`.
* `@media screen and (max-device-width: 480px)` is what you would use to target mobile devices like iOS Safari, Android Chrome, Opera Mobile. 
* Also, if you want to do responsive web design, you might want to look into this: [[CSS Media Query for Mobile is Fool's Gold|http://www.cloudfour.com/css-media-query-for-mobile-is-fools-gold/]].
* Take a look into the [['320 and up'|http://stuffandnonsense.co.uk/projects/320andup/]] boilerplate extension if you wan't to have more real gold when using Media Queries.
* You'll notice we're using '@media screen and (max-device-width: 480px)' rather than '@media _only_ screen and (max-device-width: 480px)' in our style sheet.  The keyword 'only' was left out.  Browsers that don't support MQ, on encountering "screen and (foo)" on a link element (to link to a separate mobile.css) will treat it as "screen".  In our case it doesn't matter and it's safe to leave 'only' out, as it's an inlined MQ within the stylesheet.
