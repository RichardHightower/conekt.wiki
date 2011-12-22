# Installation

First you will need to obtain a distro. You can either use a binary release (see the downloads link on the main page) or [build from source] (https://github.com/purplefox/vert.x/wiki/Build-instructions).

Currently it's recommended you build your own distro from master since things are moving so fast you'll miss out on features / fixes otherwise. This will settle down as the project matures.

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

To run do anything with vert.x you use the `vertx` command. If you've installed vert.x it will be on your PATH.

Type `vertx` to see the command line options it takes.

## Vert.x applications

First we must talk a little about vert.x applications.

vert.x supports applications written in Java, Ruby, Groovy, and JS (Groovy and JS support is currently a work in progress).

#### Java

A Java application in vert.x is a class which implements the interface `org.vertx.java.core.app.VertxApp`. `VertxApp` contains methods `start()` and `stop()`. The `start()` method is called when the application is deployed, and the `stop()` method is called when the application is undeployed. You should put any application cleanup code in the `stop()` method.

#### Ruby

A Ruby application in vert.x is simply a Ruby script. When the application is deployed, the script is run. When the application is undeployed, an optional top level method called `vertx_stop` is called. You should put any application cleanup in this method.

#### Groovy

A Groovy application in vert.x is simply a Groovy script. When the application is deployed, the script is run. When the application is undeployed, an optional top level method called `vertxStop()` is called. You should put any application cleanup in this method.

#### JavaScript

TODO

## To run a single application in its own vert.x instance

The easiest way to run a vert.x application is to run an application in its own vert.x instance (its own JVM).

This is done with the command `vertx run`

`vertx run` takes the following parameters:

`-java` (if it's a Java application)
`-ruby` (if it's a Ruby application)
`-groovy` (if it's a Groovy application)
`-js` (if it's a JavaScript application)

If no language option is specified, Java will be assumed.

`-main <main>` (mandatory parameter)

If the application is Java, `main` is the fully qualified class name of the class that implements `VertxApp` and will be used to start the application.

If the application is Ruby, Groovy or JavaScript, main is the name of the script that's the entry point to the application.

`-cp <classpath/include path>` (mandatory parameter)

Path where to find the classes/scripts that make up the application. The path can have many entries separated by colon ':'. It can also contain entries to specific jars, zips, or other resources required by the application.

`-instances <instances>` (optional parameter)

The number of instances of the application to start. By default vert.x will instantiate a number of application instances equal to the number of cores on the server, all running in the same vert.x instance. Each vert.x instance always runs with the same event loop, so this is how you scale a vert.x application across multiple cores.

Here are some examples of `vertx run`

To run a Java application:

`vertx run -main org.acme.myapp.MyMain -cp myapp/classes`

To run a Ruby application:

`vertx run -ruby -main my_app.rb -cp lib`

To run a Groovy application:

`vertx run -groovy -main MyApp.groovy -cp scripts:jars/some_other_lib.jar`

To run a JavaScript application:

`vertx run -js -main myapp.js -cp lib`

## To run vert.x in server mode

Alternatively vert.x can be run in 'server mode'.

A vert.x server instance is a multi-tenant container which allows multiple instances of multiple applications to be deployed to it. Each application instance runs in its own classloader so is isolated from other running application instances.

To run a vert.x server use the command:

`vertx start`

To stop a vert.x server use the command:

`vertx stop`

By default the vert.x server will listen on port 25571 for requests to deploy/undeploy applications.

If you have multiple vert.x instances on a single host you can tell them to listen on different ports by specifying the `port` flag when starting the instance, e.g. :

`vertx start -port 25580`

If you want to stop a specific vert.x server instance you can also specify the `-port` option when stopping it:

`vertx stop -port 25580`

### Deploying and undeploying application to a vert.x server

To deploy an application to a running vert.x server instance you use the command:

`vertx deploy`

This takes the exact same parameters as the `vertx run` command with the same semantics, and it adds the following parameters:

`-name <name>` (optional parameter)

You can give the deployed application a name. This is used to reference the application if you subsequently need to undeploy it. If you omit this parameter a name will be auto-generated.

`-port <port>` (optional parameter)

This is used to specify which local vert.x server instance you wish to deploy to (if you have more than one). Default is 12571. 

For example:

`vertx deploy -name sales_application -port 23457 -ruby -main sales_app.rb -cp some_dir -instances 12`

`vertx deploy -groovy -main MyApp.groovy -cp .`

vert.x applications can only currently be deployed to servers running on the same physical machine.

To undeploy a running vert.x application you use the command:

`vertx undeploy -name <name>` Where name is the name of the application you want to deploy.

## Running vert.x in clustered mode

Both vert.x server instances and applications running in their own vert.x instances can be run in clustered mode.

This is done by adding the parameter `-cluster` to the `vertx start` or `vertx run` command. For example:

`vertx start -cluster`

`vertx run -cluster -ruby -main my_app.rb -cp some_dir -instances 4`

Running vert.x in clustered mode enables the vert.x nodes to form a global event bus. 

By default, clustered vert.x instances will listen on port 25500 for cluster connections from other nodes. If you want to run multiple clustered vert.x instances on a single host you can change this port by specifying the `cluster-port` flag when starting the instance, e.g. :

`vertx start -cluster -cluster-port 25501`.

Don't confuse `cluster-port` with `port`. The former is used for forming cluster connections between vert.x nodes. The latter is used for deploying / undeploying vert.x applications to vert.x instances.

# Running the Examples

### Java

Java examples are [here] (https://github.com/purplefox/vert.x/tree/master/src/examples/java "Java examples")

Examples must be run from a distro. First install the distro, then cd to the examples/java directory.

Then read the README there.

### Ruby

Ruby examples are [here] (https://github.com/purplefox/vert.x/tree/master/src/examples/ruby "Ruby examples")

Examples must be run from a distro. First install the distro, then cd to the examples/ruby directory.

Then read the README there.

### Groovy

Groovy examples are [here] (https://github.com/purplefox/vert.x/tree/master/src/examples/groovy "Groovy examples")

Examples must be run from a distro. First install the distro, then cd to the examples/ruby directory.

Then read the README there.
