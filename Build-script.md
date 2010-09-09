navigate into the build folder:

    cd build

build your site:

    ant build


there are a few different build options:

    ant build # minor html optimizations (extra quotes removed). inline script/style minified 
    ant buildkit # all html whitespace retained. inline script/style minified 
    ant minify # above optimizations plus full html minification
    ant text # same as build but without image (png/jpg) optimizing