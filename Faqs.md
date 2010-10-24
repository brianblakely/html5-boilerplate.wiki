## If I don't want to support IE6 and I don't want my sites to be IE6 compatible so I can make them lighter, what parts should I remove?

* The conditional comments around the body (or in the latest builds the html) tag and the conditional include of support for transparent pngs at the bottom should be sufficient in the HTML.  

* In the CSS, just remove all selectors that start with .ie6.

* If you've given up on IE6 users, you could [[prompt for chromeframe install|http://www.chromium.org/developers/how-tos/chrome-frame-getting-started#TOC-Detecting-Google-Chrome-Frame-and-P]].

## Why is the analytics code at the bottom? Google recommends we put it in the head

* The advantage to placing it in the head is that you will track a users' pageview even if they leave the page before it has been fully loaded. It would not be a good idea to count that as a page view.

* There could be some cases where very customized analytics is in place and you want that level of control and visibility. But I don't think that is the 80% case.

## How should script.js and plugin.js be used? What should go in these files?

## What is profiling, and how do I use it, why do I want it?

## What if I want a different JavaScript Library?

## What are the print styles and why do you need them?