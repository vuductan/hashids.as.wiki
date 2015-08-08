A collection of examples of using ANT to automate building flash apps/games. It's meant to be a cook book or a learning resource, therefore
each example is as small as possible and should be self-describing. 

Make your build continuous integration ready!

Introduction
------------

### Environment

#### Java

At first of all, you have to install [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (Java Runtime Environment). To check everything works as expected, just type `$ java` to your terminal.

#### ANT

Then you have to download ANT from http://ant.apache.org/bindownload.cgi. Just extract the downloaded .zip file into the, let's say `~/sdks/ant` directory, set `ANT_HOME` environment variable to this location and add `ANT_HOME` to `PATH`:

`${ANT_HOME}/bin` (MacOS) or `%ANT_HOME%/bin` (Windows)

To check everything works as expected, just type `$ ant` to your terminal.

> If you are using MacOS you can install ANT with [brew](http://brew.sh/): `$ brew install ant`

#### AIR SDK

If you are using Adobe Flash Builder 4.7, you can find the AIR SDK at `/Applications/Adobe Flash Builder 4.7/eclipse/plugins/com.adobe.flash.compiler_4.7.0.349722` (MacOS) or `C:\Program Files (x86)\Adobe\Adobe Flash Builder 4.7\eclipse\plugins\com.adobe.flash.compiler_4.7.0.349722` (Windows).

Otherwise, you can download it from http://www.adobe.com/devnet/air/air-sdk-download.html. Just extract it into the, let's say `~/sdks/air` directory.

#### FLEX SDK

If you are using Adobe Flash Builder 4.7, you can find the Flex SDKs directory at `<FlashBuilder_installation_location>/sdks`.

Otherwise, you have to download and install it manually. I personally prefer release by Adobe, which can be downloaded from http://www.adobe.com/devnet/flex/flex-sdk-download.html. Just extract it into the, let's say `~/sdks/flex` directory. But you may want to use the latest version of the Flex SDK, which is currently developed by Apache. If so, you can install it using their http://flex.apache.org/installer.html.

You should set the `FLEX_HOME` environment variable and add it to `PATH`.

### Compilers and tools

#### mxmlc

You use the application compiler to compile SWF files from your ActionScript and/or MXML source files.

 - [Using mxmlc, the application compiler](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7fcc.html)
 - [compiler options](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7a92.html)

#### compc

You use the component compiler to generate a SWC file from component source files and other asset files such as images and style sheets.

 - [Using compc, the component compiler](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7fd2.html)
 - [About the component compiler options](http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7a80.html)

#### amxmlc

You can compile the ActionScript and MXML assets of your AIR application with the command line MXML compiler (amxmlc).

 - [Compiling an AIR application with the amxmlc compiler](http://help.adobe.com/en_US/AIR/1.5/devappsflex/WS5b3ccc516d4fbf351e63e3d118666ade46-7fa1.html)

#### acompc

Use the component compiler, acompc, to compile AIR libraries and independent components.

 - [Compiling an AIR component or library with the acompc compiler](http://help.adobe.com/en_US/AIR/1.5/devappsflex/WS5b3ccc516d4fbf351e63e3d118666ade46-7f60.html)

#### ASDoc

[ASDoc](http://help.adobe.com/en_US/flex/using/WSd0ded3821e0d52fe1e63e3d11c2f44bb7b-7fe7.html) is a command-line tool that you can use to create API language reference documentation as HTML pages from the ActionScript classes and MXML files.

#### ADT

The [AIR Developer Tool](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7fd9.html) is a multi-purpose, command-line tool for developing AIR applications. You can use ADT to perform the following tasks:

 - Package an AIR application as an .air installation file
 - Package an AIR application as a native installer—for example, as a .exe installer file on Windows, .ipa on iOS, or .apk on Android
 - Package a native extension as an AIR Native Extension (ANE) file
 - Sign an AIR application with a digital certificate
 - Change (migrate) the digital signature used for application updates
 - Determine the devices connected to a computer
 - Create a self-signed digital code signing certificate
 - Remotely install, launch, and uninstall an application on a mobile device
 - Remotely install and uninstall the AIR runtime on a mobile device

#### ADL

Use the [AIR Debug Launcher](http://help.adobe.com/en_US/AIR/1.5/devappshtml/WS5b3ccc516d4fbf351e63e3d118666ade46-7fd7.html) to run both SWF-based and HTML-based applications during development. Using ADL, you can run an application without first packaging and installing it. By default, ADL uses a runtime included with the SDK, which means you do not have to install the runtime separately to use ADL.