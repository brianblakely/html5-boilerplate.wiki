Granularly adjust the way your application interacts with search engines, browsers, and other applications with easy-to-include elements within the <code>&lt;head&gt;</code> of your HTML documents.

**Contributor:** [[Brian Blakely|https://github.com/brianblakely]] (Gmail: anewpage.media)

### &lt;head&gt;
  
##### [[DNS prefetching|http://html5boilerplate.com/docs/DNS-Prefetching]]    
**&#9733; Enable manual DNS prefetching.**

Make a DNS handshake with a foreign domain, so the connection goes faster when the user eventually needs to access it.  This works well for loading in assets (like images) from another domain, or a JavaScript library from a CDN.
```
<link rel="dns-prefetch" href="//example.com">
<link rel="dns-prefetch" href="//ajax.googleapis.com">
```
You can use as many of these as you need, but it's best if they are all immediately after the [[Meta Charset|https://developer.mozilla.org/en/HTML/Element/meta#attr-charset]] element (which should go right at the top of the &lt;head&gt;), so the browser can act on them ASAP.

**&#9733; Disable automatic DNS prefetching.**

```
<meta http-equiv="x-dns-prefetch-control" content="off">
```
**_WARNING:_** THIS MAY MAKE YOUR SITE SLOWER IF YOU RELY ON RESOURCES FROM FOREIGN DOMAINS.

##### Read a lot more on our comprehensive page about [[DNS prefetching|http://html5boilerplate.com/docs/DNS-Prefetching]]  


##### Search
**&#9733; Direct Search Spiders to Your Sitemap**

[[Learn how to make a sitemap|http://www.sitemaps.org/protocol.php]]

```
<link rel="sitemap" type="application/xml" title="Sitemap" href="/sitemap.xml">
```

**&#9733; Hiding pages from search engines**

According to Heather Champ, former community manager at flickr, you should not allow search engines to index your "Contact Us" or "Complaints" page if you value your sanity. This is an HTML-centric way of achieving that.

```
<meta name="robots" content="noindex">
```
**_WARNING:_** DO NOT INCLUDE ON PAGES THAT SHOULD APPEAR IN SEARCH ENGINES.


**&#9733; Firefox and IE Search Plugins**

Sites with in-site search functionality should be strongly considered for a browser search plugin.  A "search plugin" is an XML file which defines how your plugin behaves in the browser. [[How to make a browser search plugin|http://www.google.com/search?ie=UTF-8&q=how+to+make+browser+search+plugin]].
```
<link rel="search" title="" type="application/opensearchdescription+xml" href="">
```

##### Suppress IE6 Image Toolbar
Kill IE6's pop-up-on-mouseover toolbar for images that can interfere with certain designs and be pretty distracting in general.

```
<meta http-equiv="imagetoolbar" content="false">
```
    
##### IE9 Pinned Sites
Enabling your application for pinning will allow IE9 users to add it to their Windows Taskbar and Start Menu.  This comes with a range of new tools that you can easily configure with the elements below.  See more [[documentation on IE9 Pinned Sites|http://msdn.microsoft.com/en-us/library/gg131029.aspx]].

**&#9733; Name the Pinned Site for Windows**

Without this rule, Windows will use the page title as the name for your application.

```
<meta name="application-name" content="Sample Title">
```

**&#9733; Give Your Pinned Site a Tooltip**

You know — a tooltip.  A little textbox that appears when the user holds their mouse over your Pinned Site's icon.

```
<meta name="msapplication-tooltip" content="A description of what this site does.">
```

**&#9733; Set a Default Page for Your Pinned Site**

If the site should go to a specific URL when it is pinned (such as the homepage), enter it here. One idea is to send it to a special URL so you can track the number of pinned users, like so: http://www.example.com/index.html?pinned=true

```
<meta name="msapplication-starturl" content="http://www.example.com/index.html?pinned=true">
```

**&#9733; Recolor Internet Explorer's Controls Manually**

IE9 will automatically use the overall color of your Pinned Site's favicon to shade its browser buttons.  UNLESS you give it another color here. Only use named colors ("red") or hex colors ("#f00").

```
<meta name="msapplication-navbutton-color" content="#f00">
```

**&#9733; Manually Set the Window Size of a Pinned Site**

If the site should open at a certain window size once pinned, you can specify the dimensions here. It only supports static pixel dimensions. 800x600 minimum.

```
<meta name="msapplication-window" content="width=800;height=600">
```

**&#9733; Jump List (Right-Click) "Tasks"**

Add Jump List Tasks that will appear when the Pinned Site's icon gets a right-click. Each Task goes to the specified URL, and gets its own mini icon (essentially a favicon, a 16x16 .ICO).  You can add as many of these as you need.
```
<meta name="msapplication-task" content="name=Task 1;action-uri=http://host/Page1.html;icon-uri=http://host/icon1.ico">
<meta name="msapplication-task" content="name=Task 2;action-uri=http://microsoft.com/Page2.html;icon-uri=http://host/icon2.ico">
```

##### Facebook Open Graph Data
You can control the information that Facebook displays when users share your site.  Below are just the most basic data points you might need.  Take full advantage of Facebook's support for complex data and activity by following the [[OpenGraph tutorial|https://developers.facebook.com/docs/opengraph/tutorial/]].
```
<meta property="og:title" content="">
<meta property="og:description" content="">
<meta property="og:image" content="">
```

##### URLs
**&#9733; Canonical URL**

Signal to search engines and others "Use this URL for this page!" Useful when parameters after a # or ? is used to control the display state of a page.  `http://www.example.com/cart.html?shopping-cart-open=true` can be indexed as the cleaner, more accurate `http://www.example.com/cart.html`.

```
<link rel="canonical" href="">
```

**&#9733; Official Shortlink**

Signal to the world "This is the shortened URL to use this page!" Poorly supported at this time.  Learn more by reading the [[article about shortlinks on the Microformats wiki|http://microformats.org/wiki/rel-shortlink]].

```
<link rel="shortlink" href="h5bp.com">
```

##### News Feeds
**&#9733; RSS**

Have an RSS feed? Link to it here. Want to [[learn how to write an RSS feed from scratch|http://www.rssboard.org/rss-specification]]?

```
<link rel="alternate" type="application/rss+xml" title="RSS" href="/rss.xml">
```

**&#9733; Atom**

Atom is similar to RSS, and you might prefer to use it instead of or in addition to it. [[See what Atom's all about|http://www.atomenabled.org/developers/syndication/]].

```
<link rel="alternate" type="application/atom+xml" title="Atom" href="/atom.xml">
```

##### Pingbacks
Your server may be notified when another site links to yours. The href attribute should contain the location of your pingback service.
```
<link rel="pingback" href="">
```

* High-level explanation: http://codex.wordpress.org/Introduction_to_Blogging#Pingbacks
* Step-by-step example case: http://www.hixie.ch/specs/pingback/pingback-1.0#TOC5
* PHP pingback service: http://blog.perplexedlabs.com/2009/07/15/xmlrpc-pingbacks-using-php/

##### Humans.txt
If you want, you can also add a reference to the [humans.txt](http://humanstxt.org/Standard.html):

```
<link rel="author" href="/humans.txt">
```
  
### &lt;/head&gt;