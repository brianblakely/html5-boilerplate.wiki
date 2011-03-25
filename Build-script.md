## What it does

* Combines and minifies javascript (via yui compressor)
* Combines and minifies CSS
* Optimizes JPGs and PNGs (with jpegtran & optipng)
* Removes development only code (any remaining console.log files, profiling, test suite)
* Basic to aggressive html minification (via htmlcompressor)
* Revises the file names of your assets so that you can use heavy caching (1 year expires).
* Upgrades the .htaccess to use heavier caching
* Updates your HTML to reference these new hyper-optimized CSS + JS files
* Updates your HTML to use the minified jQuery instead of the development version
* Remove unneeded references from HTML (like a root folder favicon)

## How to Use

### If you're on Mac or Linux...

You've got all your dependencies pre-installed, likely.

### If you're on Windows...

* Get the [[Java JRE|http://www.oracle.com/technetwork/java/javase/downloads/index.html]] (or JDK)
* Get [[WinAnt|http://code.google.com/p/winant/]] and point the installer to `Program Files/Java/jre6/bin/`
* Then open up a command line interface by doing Start Menu > Run > `cmd.exe`.  
  * And of course, navigate to your project folder.
* However, We created a friendly `runbuildscript.bat` file for you windows users if you'd like to avoid the command line. 

Navigate into the build folder:

    cd build

Build your site:

    ant build


There are a few different build options:

    ant build     # minor html optimizations (extra quotes removed). inline script/style minified (default)
    ant buildkit  # all html whitespace retained. inline script/style minified 
    ant basics    # same as build minus the basic html minfication
    ant minify    # same as build plus full html minification
    ant text      # same as build but without image (png/jpg) optimizing

Your build will be added to the `publish/` folder. **BOOM!** you're done.

## Configuration

You can override what folders and files you want to operate on in `project.properties`. All the default configuration is in `default.properties`. 

You might also need to dig into the `build.xml` to make stuff happen. It might look a little scary, but, trust us, it used to be much scarier! ;)


You can now add multiple stylesheets to the project (defined in the `project.properties` file) and they will be concatenated into 1 file, with any default stylesheets defined in the `default.properties` file being added at the end.

Adding new 'pages' (html, php, etc) is handled in the same way and the script should iterate through any files listed here and update the css / javascript references as per the original script

We have also added the ability to define 'environments' for the build process. The original targets still exist, and run the same functions, however each target now has a prod, test and dev environment too. 



#### Here is how the environments work:
* `dev` - Increases build number, cleans and copies the build and optimises any images if the target originally did
* `test` - Runs everything that the original target did, however it does not strip the console.log or profiling parts
* `prod` (default) - Runs everything the original target did

To run it you simply use `ant <target> -Denv=<environment>`

    ant build -Denv=dev

If you don't provide the env variable it will use the production environment


## Configuration Cookbook

The following outlines some basic (and not so basic tasks) that you might need to accomplish when using the build script. 

As always, feel free to pitch in and add your own examples. 

### Basic Tasks

Almost every project that uses the build script will need to add/delete or move files and folders from the build script. In the simplest cases this can be achieved by editing the `project.properties` file included in `build/config/`

#### Moving and renaming folders

For something as simple as changing the name of the CSS directory from "css" to "styles" add the following to the "Directory Structure" section

     # Directory Structure
     #
     # Override any directory paths specific to this project
     #
     dir.css	= styles

Some folks like to park static assets in a separate folder to segregate them out from the rest of the application code. If, for example, you wanted to move all of your static files to a folder named "_assets", your Directory Structure section would look something like this:

     # Directory Structure
     #
     # Override any directory paths specific to this project
     #
     dir.js = _assets/js
     dir.css = _assets/css
     dir.images = _assets/images

### Advanced Tasks 
The following require a bit more work, often touching on editing or creating tasks in the build.xml itself

#### Minifying HTML in a PHP based project
If you are working with PHP-HTML files and would like to minify the HTML within them there's a couple of things you have to do:

1. List the files in your project.properties's `file.pages` array.

2. Open up build.xml, go to the -htmlcompress block (around line 652), add the argument to preserve php:
 
   `<arg line="--preserve-php"/>`

3. Within that block, modify the mapper's from & to extension values from html to php

   `<mapper type="glob" from="*.php" to="../${dir.publish}/*.php"/>`
  

Save and go! Run 'ant minify' and Bob's your uncle.

#### CSS Minification on Windows
If you're on a Windows machine you may have to do some configuration to get the PHP-based, CSS Compressor powered -css task to run. There are two approaches- switching to Java based tool or configuring windows to be able to run PHP scripts on the command line.

#### Adding PHP to the windows command line
Here's a handy tutorial for adding PHP to the windows command line - [[http://php.net/manual/en/install.windows.commandline.php]]

#### Switching to a Java based tool
Since, you're using ANT it's a guarantee you've got Java already installed and running on the command line. It's therefore a straightforward option to switch to the already supplied YUI Compressor to do CSS minification. This involves editing the build.xml file. The good news is, it should be as simple as replacing the existing -css task  


```xml
<target name="-css" description="Concatenates and Minifies any stylesheets listed in the file.stylesheets property">
    <echo message="Minifying css..."/>
    
    <concat destfile="./${dir.publish}/${dir.css}/style-${build.number}.css">
        <filelist dir="./${dir.publish}/${dir.css}" files="${stylesheet-files}"/>
    </concat>
    <apply executable="php" parallel="false">
        <fileset dir="./${dir.publish}/${dir.css}/" includes="style-${build.number}.css"/>
        <arg line="-f"/>
        <arg path="./${dir.build.tools}/${tool.csscompressor}"/>
        <srcfile/>
        <redirector>
            <outputmapper type="glob" from="style-${build.number}.css" to="./${dir.publish}/${dir.css}/style-${build.number}.min.css"/>
        </redirector>
    </apply>
    <replace token="style.css" value="style-${build.number}.min.css" dir="${dir.publish}" includes="${page-files}"/>
</target>
```
    
with the following:

```xml
<target name="-css" depends="-load-build-info" description="Concatenates and Minifies any stylesheets listed in the file.stylesheets property">
    <echo message="Minifying css..."/>
    <concat destfile="./${dir.publish}/${dir.css}/style-${build.number}.css">
        <filelist dir="./${dir.publish}/${dir.css}" files="${stylesheet-files}"/>
    </concat>
    <apply executable="java" parallel="false">
        <fileset dir="./${dir.publish}/${dir.css}/" includes="style-${build.number}.css"/>
        <arg line="-jar"/>
        <arg path="./${dir.build.tools}/${tool.yuicompressor}"/>
        <srcfile/>
    <redirector>
        <outputmapper type="glob" from="style-${build.number}.css" to="./${dir.publish}/${dir.css}/style-${build.number}.min.css"/>
    </redirector>
    </apply>
    <replace token="style.css" value="style-${build.number}.min.css" dir="${dir.publish}" includes="${page-files}"/>
</target>
```

### Controlling the order of JavaScript
If you want to concatenate several JavaScript files and the order is important then you can replace the wildcard based concat with specific file names. It's more work, but hopefully you won't have to tweak  this too often. 

For example, the JavaScript task (around line 445) will go from: 
```xml
    <target name="-js.main.concat" depends="-load-build-info" description="(PRIVATE) Concatenates the JS files in dir.js">
        <echo message="Concatenating Main JS scripts..."/>
        <concat destfile="./${dir.publish}/${dir.js}/scripts-${build.number}.js">
            <fileset dir="./${dir.publish}/">
                <include name="**/${dir.js.main}/*.min.js"/>
                <exclude name="**/${dir.js.mylibs}/*.js"/>
                <exclude name="**/${dir.js.libs}/*.js"/>
            </fileset>      
        </concat>
    </target>
```
to this:

```xml
    <!-- JAVASCRIPT -->
    <target name="-js.main.concat" depends="-load-build-info" description="(PRIVATE) Concatenates the JS files in dir.js">
        <echo message="Concatenating Main JS scripts..."/>
        <concat destfile="./${dir.publish}/${dir.js}/scripts-${build.number}.js">
<!--Add one entry for every file-->
	        <fileset file="./${dir.publish}/${dir.js}/plugins.js" />
      		<fileset file="./${dir.publish}/${dir.js}/script.js" />
        </concat>
    </target>
```
## Some notes

 * The build script makes some assumptions about how your javascript files are sorted. 
   * `/js/libs/` contains files from boilerplate. These are minified but not concatenated with others. Modernizr should be alone in the head. jQuery might be pulled off the CDN, and the pngfix is IE6 only.
   * `/js/mylibs/` has your other javascript libraries and plugins.. All files in here will be minified (unless they end with `.min.js`) and then concatenated together.
   * plugins.js and script.js in the `/js/` folder are all yours. these will also be min'd and concat'd (after) with the mylibs files.
 * When the build script changes your HTML to reference the new min'd script (usually named something like `scripts-002.min.js`) it looks for some HTML comments which refer to the beginning and end of the script block. Currently it looks for `<!-- scripts concatenated ` and `<!-- end scripts-->`. If you change or strip these comments, the build script will kinda die. :)
 * It likes your filename extensions to be lowercase. Some things might be skipped if you use a `.JPG` extension, for example.
 * Right now, the build.xml et all all have to be in the `./build/` folder. You can't rename it.
 * so all of mylibs min files go into /libs-xxx.min.js
 * all scripts/*.min.js go into scripts-xxx.min.js
 * and then those get smushed together into scripts-xxx.min.js again.
 * Check out issue [[#165 |https://github.com/paulirish/html5-boilerplate/issues#issue/165]] for everything that's planned for next version

## Platforms

It should work fine on Windows, Mac and Linux. We are committed to this working cross-platform.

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

## Easy VCS-based deployment

Check out the entire repo incl the `build/` folder onto your server. 

Then go into `build/` and run ant.

Then drop this into the top of your .htaccess:

    RewriteEngine On
    RewriteCond $1 !^yourapp/publish/
    RewriteRule ^(.*)$ yourapp/publish/$1 [L]
    # and change yourapp to your actual checkout folder name

This allows you to serve a subfolder as if its the root of your site. So now to update production you can just to do a `git pull && cd build && ant build` or what have you, whenever you want it updated.


## Ports

It has been roughly ported to Rake:  [[http://github.com/avdgaag/html5-boilerplate/commits/rake]] (a while ago)