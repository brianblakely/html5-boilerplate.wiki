# Common Analytics Augments

## Track jQuery AJAX Requests in Google Analytics

An article by @JangoSteve explains how to [track jQuery AJAX Requests in Google Analytics](http://www.alfajango.com/blog/track-jquery-ajax-requests-in-google-analytics/).

All you need is to add to the js/plugins.js :

```javascript
/*
 * Log all jQuery AJAX requests to Google Analytics
 * See: http://www.alfajango.com/blog/track-jquery-ajax-requests-in-google-analytics/
 */
if (typeof _gaq !== "undefined" && _gaq !== null) {
  $(document).ajaxSend(function(event, xhr, settings){
    _gaq.push(['_trackPageview', settings.url]);
  });
}
```