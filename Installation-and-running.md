# Installation

First you will need to obtain a distro. You can either use a binary release (see the downloads link on the main page) or [build from source] (https://github.com/purplefox/vert.x/wiki/Build-instructions).

### Pre-requisites

* Operating system: vert.x currently runs on Linux and OSX. If you're on Windows, create a Linux virtual machine using your favourite virtualisation software and use that.
* Everyone will need JDK, version 1.7.0 or later. You can use OpenJDK or the official Oracle JDK. Make sure the JDK bin directory is on your PATH.

#### Java API

If you're just using the Java API you just need the JDK installed. If you want to run the Java examples from the distro, you will need Apache ant installed too.

#### Ruby API

If you're using the Ruby API you will also need to install JRuby, version 1.6.4 or later. Make sure you set the JRUBY_HOME environment variable to point to the base of your JRuby installation.

#### Groovy API

TODO

### To install the distro

Unzip the distro somewhere, e.g. in your home directory

Make sure the bin directory from the distro is on your PATH.

# Running stuff

To run do anything with vert.x you use the 'vertx' command. If you've installed vert.x it will be on your PATH.

Type 'vertx' to see the command line options it takes.

## Vert.x applications

First we must talk a little about vert.x applications.

vert.x supports applications written in Java, Ruby and Groovy (JS TODO)

#### Java

A Java application in vert.x is a class which implements the interface 'org.vertx.java.core.app.VertxApp'. VertxApp contains methods start() and stop(). The start() method is called when the application is deployed, and the stop() method is called when the application is undeployed. You should put any application cleanup code in the stop() method.

#### Ruby

A Ruby application in vert.x is simply a Ruby script. When the application is deployed, the script is run. When the application is undeployed, an optional top level method called vertx_stop method is called. You should put any application cleanup in this method.

#### Groovy

TODO

#### JavaScript

TODO

## To run a single application in its own vert.x instance

The easiest way to run a vert.x application is to run an application in its own vert.x instance (its own JVM).

This is done with the command 'vertx run'

'vertx run' takes the following parameters:

-java (if it's a Java application)
-ruby (if it's a Ruby application)
-groovy (if it's a Groovy application)
-js (if it's a JavaScript application)

If no language option is specified, Java will be assumed.

-main <main> (mandatory parameter)

If the application is Java, main is the fully qualified class name of the class that implements VertxApp and will be used to start the application.

If the application is Ruby, Groovy or JavaScript, main is the name of the script that's the entry point to the application.

-cp <classpath/include path> (mandatory parameter)

Path where to find the classes/scripts that make up the application. The path can have many entries separated by colon ':'. It can also contain entries to specific jars, zips, or other resources required by the application.

-instances <instances> (optional parameter)

The number of instances of the application to start. By default vert.x will instantiate a number of application instances equal to the number of cores on the server, all running in the same vert.x instance. Each vert.x instance always runs with the same event loop, so this is how you scale a vert.x application across multiple cores.





TODO rewrite this section

### To run vert.x in server mode

A vert.x server instance is a multi-tenant container which allows multiple instances of multiple applications to be deployed to it. Each application instance is isolated from other running application instances.

To run a vert.x instance 'vertx start'

By default the vert.x instance will listen on port 25571 for requests to deploy/undeploy applications.

If you have multiple vert.x instances on a single host you can tell them to listen on different ports by specifying the 'port' flag when starting the instance, e.g. : 'vertx start -port 25580'

Multiple vert.x instances can also be run in clustered mode. This enables them to form a global event bus. To start a vert.x instance in clustered mode type 'vertx start -cluster'.

By default, clustered vert.x instances will listen on port 25500 for cluster connections from other nodes. If you want to run multiple clustered vert.x instances on a single host you can change this port by specifying the 'cluster-port' flag when starting the instance, e.g. : 'vertx start -cluster -cluster-port 25501'.

### To deploy an application to vert.x server instance

Once you have a vert.x instance running, you can deploy an application.

#### Java

A Java application in vert.x is a class which implements the interface 'org.vertx.java.core.app.VertxApp'. VertxApp contains methods start() and stop(). The start() method is called when the application is deployed, and the stop() method is called when the application is undeployed. You should put any application cleanup code in the stop() method.

To deploy your application type 'vertx deploy -main org.foo.MyMainClass -cp my_classpath'

Where org.foo.MyMainClass is a fully qualified class name of your main class.

Where my_classpath is a classpath which allows org.foo.MyMainClass to be located along with any other dependencies of your application

If you want to give your deployed application a name, specify the -name flag, otherwise the system will generate one for you.

If you want to specify how many instances of your application are deployed, use the -instances flag. By default the number of instances will be chosen to match the number of cores on your server.

#### Ruby

A Ruby application in vert.x is a Ruby script. When the application is deployed, the script is run. When the application is undeployed, the top level vertx_stop method is called. You should put any application cleanup in this method.

To deploy your application type 'vertx -ruby deploy -main my_script.rb -cp my_classpath'

Where my_script.rb is the name of your Ruby script.

Where my_classpath is a classpath which allows my_script.rb to be located along with any other dependencies of your application

#### Groovy

TODO

#### General

If you want to give your deployed application a name, specify the -name flag, otherwise the system will generate one for you.

If you want to specify how many instances of your application are deployed, use the -instances flag. By default the number of instances will be chosen to match the number of cores on your server.

### To undeploy an application

'vertx undeploy -name app_name'

Where app_name is the name you used when deploying the application.

## Examples

### Java

Java examples are [here] (https://github.com/purplefox/vert.x/tree/master/src/examples/java "Java examples")

Examples must be run from a distro. First install the distro, then cd to the examples/java directory.

Then read the README there.

### Ruby

Ruby examples are [here] (https://github.com/purplefox/vert.x/tree/master/src/examples/ruby "Ruby examples")

Examples must be run from a distro. First install the distro, then cd to the examples/ruby directory.

Then read the README there.