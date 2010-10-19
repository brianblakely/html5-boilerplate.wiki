## If I don't want to support IE6 and I don't want my sites to be IE6 compatible so I can make them lighter, what parts should I remove?

* The conditional comments around the body (or in the latest builds the html) tag and the conditional include of support for transparent pngs at the bottom should be sufficient in the HTML.  

* In the CSS, just remove all selectors that start with .ie6.

* If you've given up on IE6 users, you could [[prompt for chromeframe install|http://www.chromium.org/developers/how-tos/chrome-frame-getting-started#TOC-Detecting-Google-Chrome-Frame-and-P]].
