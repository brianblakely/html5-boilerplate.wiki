### reset
* The Reset styles are based on Eric Meyer's reset styles [[updated for HTML5 elements by Rich Clark|http://html5doctor.com/html-5-reset-stylesheet/]].  
* Set `display: block` for HTML5 elements as browsers treat them as inline elements.
* quotes and block quotes require resetting twice as [[Safari does not support the "quotes" property|http://www.paulchaplin.com/blog/css-reset-and-quirky-quotes]].
* The anchor is reset separate from all other elements as it should not have `outline: 0`.
* `abbr[title], dfn[title]` does not specify a border color so it defaults to the text color it inherits (which would be `color` specified or inherited.

### Font Styles
* Uses [[Yahoo’s CSS Fonts|http://developer.yahoo.com/yui/3/cssfonts/]].
* Yahoo also has a font-reset for `table` element but it is already covered in Reset styles above, so it has been removed.
* Finding a font that does not alter radically in size across all browsers is a nightmare solved with `font-family: monospace, sans-serif;`

### base styles

* ` -ms-interpolation-mode: bicubic;` does much better image resizing. It is a default in IE8 and unimplemented in IE6, so we only need it on IE7. Firefox has a similar style `image-rendering:optimizeQuality;` but it is a default, so we don't need to include it in the styles.



### print styles


### media queries