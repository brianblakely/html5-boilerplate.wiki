## What it does 

* combines and minifies javascript (via yui compressor)
* combines and minifies css
* optimizing jpgs and pngs (with jpegtran & optipng)
* removes development only code (any remaining console.log's, profiling, test suite)
* basic to agressive html minification (via htmlcompressor)
* rev's the filenames of your assets so you can use heavy caching (1yr expires) because the filename will be different every deployment.
* updates your HTML to references these new hyper-optimized css + js files.
* updates your HTML to use the minified jQuery instead of the development version

### Check it out

All of this was just added to the boilerplate. Look in the build folder.

## How to Use

navigate into the build folder:

    cd build

build your site:

    ant build


there are a few different build options:

    ant build     # minor html optimizations (extra quotes removed). inline script/style minified (default)
    ant buildkit  # all html whitespace retained. inline script/style minified 
    ant minify    # above optimizations plus full html minification
    ant text      # same as build but without image (png/jpg) optimizing

Your build will be added to the `publish/` folder. **BOOM!** You're done.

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

It should work fine on windows, mac and linux. Being cross-platform is a goal

### Dependencies

On linux/mac the image tasks assume you have jpegtran (part of the libjpeg-progs package [[http://www.ijg.org/ ]]) and optipng ([[http://optipng.sourceforge.net/]]) installed and on your path. The binaries are included for Windows users.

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

* allow more flexible inclusion of other css  (right now css is hardcoded to only style.css)
* more flexible html files inclusion
* more documentation!
* check out issue [[#165 |https://github.com/paulirish/html5-boilerplate/issues#issue/165]] for everything that's planned for next version


## Ports

It has been roughly ported to Rake:  [[http://github.com/avdgaag/html5-boilerplate/commits/rake]]