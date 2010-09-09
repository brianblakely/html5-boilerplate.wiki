## What it does 

* combines and minifies javascript (via yui compressor)
* combines and minifies css
* optimizing jpgs and pngs (with jpegtran & optipng)
* removes development only code
* basic to agressive html minification (via htmlcompressor)

### Check it out

All this stuff is currently going on in the `build` branch:
[[http://github.com/paulirish/html5-boilerplate/commits/build]]

All conversation about it is going on in issue #16: [[http://github.com/paulirish/html5-boilerplate/issues/#issue/16]]

## How to Use

navigate into the build folder:

    cd build

build your site:

    ant build


there are a few different build options:

    ant build     # minor html optimizations (extra quotes removed). inline script/style minified 
    ant buildkit  # all html whitespace retained. inline script/style minified 
    ant minify    # above optimizations plus full html minification
    ant text      # same as build but without image (png/jpg) optimizing

your build will be added to the `publish/` folder.

## Platforms

It should work fine on windows, mac and linux. Being cross-platform is a goal

### Dependencies

On linux/mac the image tasks assume you have jpegtran (part of the libjpeg-progs package [[http://www.ijg.org/ ]]) and optipng ([[http://optipng.sourceforge.net/]]) installed and on your path. The binaries are included for windows users. 

## Future

* allow more flexible inclusion of js and css  (right now css is hardcoded to only style.css)
* more flexible html files inclusion
* user configuration


## Ports

It has been roughly ported to Rake:  [[http://github.com/avdgaag/html5-boilerplate/commits/rake]]