# Changelog

## 3.0 (_coming soon_)

* The ant build script is [[removed|https://github.com/h5bp/html5-boilerplate/issues/826]] by default. It has moved to a separate repo - [[ant-build-script|https://github.com/h5bp/ant-build-script]] - and its wiki contains instructions on how to [[merge it into your HTML5 Boilerplate clone|https://github.com/h5bp/ant-build-script/wiki/install]].
* The CSS is updated to reflect recent additions to [[normalize.css|https://github.com/necolas/normalize.css]] and to provide better [[typography defaults|https://github.com/h5bp/html5-boilerplate/commit/380c4f80d83f8bca72f315bfa6a15b0c1af5b596]].
* Google Chrome Frame is no longer prompted by a script. IE6 users are served links to install Chrome Frame or visit [[Browse Happy|http://browsehappy.com/]] to choose an alternative browser.
* The viewport `meta` is no longer included `initial-scale=1`. This prevents [[iOS scaling bugs|https://github.com/h5bp/html5-boilerplate/issues/824]].
* Improved 404 design.
* Updated to Modernizr 2.5 with yepnope 1.5 and html5shiv 3.2
* Updated to jQuery 1.7.1
* [[Respond.js has been removed|https://github.com/h5bp/html5-boilerplate/commit/af98e6fc516c1e9bef640307f66cf719289890b5]]. The appropriate development strategy (or "mobile first" solution) is left up to developers to assess based on their project's needs. Worth reading the [[long discussion about this issue|https://github.com/h5bp/html5-boilerplate/issues/816]].
* Simplified JS folder structure.
* Improved .htaccess
* Simplified the project by removing the /test directory.
* `html` IE class names changed to fall-back rather than targetting specific versions.
* Google Analytics script is once again inserted using the optimized asynchronous snippet rather than Modernizr.load.
* Removes `defer` from all scripts to avoid legacy IE bugs.
