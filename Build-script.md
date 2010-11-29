## What it does

* Combines and minifies javascript (via yui compressor)
* Combines and minifies CSS
* Optimizes JPGs and PNGs (with jpegtran & optipng)
* Removes development only code (any remaining console.log files, profiling, test suite)
* Basic to aggressive html minification (via htmlcompressor)
* Revises the file names of your assets so that you can use heavy caching (1 year expires).
* Updates your HTML to reference these new hyper-optimized CSS + JS files
* Updates your HTML to use the minified jQuery instead of the development version

### Check it out

All of this was just added to the boilerplate. Look in the build folder.

## How to Use

Get [[Ant|http://ant.apache.org/]]! You probably have it if you're on mac or linux, on windows, grab [[WinAnt|http://code.google.com/p/winant/]]. Then open up a command line interface by doing Start Menu > Run > `cmd.exe`.  And of course, navigate to your project folder.

Navigate into the build folder:

    cd build

Build your site:

    ant build


There are a few different build options:

    ant build     # minor html optimizations (extra quotes removed). inline script/style minified (default)
    ant buildkit  # all html whitespace retained. inline script/style minified 
    ant minify    # above optimizations plus full html minification
    ant text      # same as build but without image (png/jpg) optimizing

Your build will be added to the `publish/` folder. **BOOM!** you're done.

## Configuration

You can override some configurable stuff in `build.properties`. All the default configuration is in `default.properties`. 

You might also need to dig into the `build.xml` to make stuff happen. It's still a work in progress so this is not a place for newbs. :)

## Some notes

 * The build script makes some assumptions about how your javascript files are sorted. 
   * `/js/libs/` contains files from boilerplate. These are minified but not concatenated with others. Modernizr should be alone in the head. jQuery might be pulled off the CDN, and the pngfix is IE6 only.
   * `/js/mylibs/` has your other javascript libraries and plugins.. All files in here will be minified (unless they end with `.min.js`) and then concatenated together.
   * plugins.js and script.js in the `/js/` folder are all yours. these will also be min'd and concat'd (after) with the mylibs files.
  * When the build script changes your HTML to reference the new min'd script (usually named something like `scripts-002.min.js`) it looks for some HTML comments which refer to the beginning and end of the script block. Currently it looks for `<!-- scripts concatenated ` and `<!-- end concatenated and minified scripts-->`. If you change or strip these comments, the build script will kinda die. :)

## Platforms

It should work fine on Windows, Mac and Linux. Being cross-platform is a goal.

### Dependencies

On Linux/Mac, the image tasks assume you have jpegtran (part of the libjpeg-progs package [[http://www.ijg.org/ ]]) and optipng ([[http://optipng.sourceforge.net/]]) installed and on your path. The binaries are included for Windows users.

#### On Mac OSX

Using [homebrew](http://mxcl.github.com/homebrew/), install the
following packages:

    brew install libjpeg optipng

Using [MacPorts](http://www.macports.org/), install the following
packages:

    port install jpeg optipng

#### On Ubuntu

Using apt, install the following packages:

    apt-get install libjpeg-progs optipng


## Future

* Allow more flexible inclusion of other css  (right now css is hardcoded to only style.css)
* More flexible html files inclusion
* More documentation!
* Check out issue [[#165 |https://github.com/paulirish/html5-boilerplate/issues#issue/165]] for everything that's planned for next version


## Ports

It has been roughly ported to Rake:  [[http://github.com/avdgaag/html5-boilerplate/commits/rake]]