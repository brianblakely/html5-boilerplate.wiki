navigate into the build folder:

.pre cd build

build your site:

.pre ant build


there are a few different build options:

pre. ant build # minor html optimizations (extra quotes removed). inline script/style minified 
ant buildkit # all html whitespace retained. inline script/style minified 
ant minify # above optimizations plus full html minification
ant text # same as build but without image (png/jpg) optimizing