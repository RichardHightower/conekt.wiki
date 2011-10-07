## Installation

First you will need to obtain a distro. You can either use a binary release or build from source.

Follow the install instructions here

### Pre-requisites

* Operating system: Node.x currently runs on Linux and OSX. If you're on Windows, create a Linux virtual machine using your favourite virtualisation software and use that.
* Everyone will need JDK, version 1.7.0 or later. You can use OpenJDK or the official Oracle JDK. Make sure the JDK bin directory is on your PATH.

#### Java API

If you're just using the Java API you just need the JDK installed. If you want to run the Java examples from the distro, you will need Apache ant installed too.

#### Ruby API

If you're using the Ruby API you will also need to install JRuby, version 1.6.4 or later. Make sure the JRuby bin directory is on your PATH

#### Groovy API

If you're using the Groovy API you will also need to install Groovy. Make sure the Groovy bin directory is on your PATH.

### To install the distro

Unzip the distro somewhere, e.g. in your home directory

Make sure the bin directory from the distro is on your PATH.

### To run node.x

#### Java

From anywhere 'nodex-java -cp my_classpath org.foo.MyMainClass'

Where org.foo.MyMainClass is a fully qualified class name of your main class.

Where my_classpath is a classpath which allows org.foo.MyMainClass to be located along with any other dependencies of your application

The nodex-java basically takes the same params as the 'java' command

#### Ruby

From anywhere 'nodex-ruby my_ruby_script.rb'

Where my_ruby_script.rb is the script to execute.

nodex-ruby takes the same arguments as the jruby command, so you can pass in -I etc as necessary, if you want to add extra
stuff to the LOAD_PATH

#### Groovy

TODO

## Examples

### Java

Java examples are [here] (https://github.com/purplefox/node.x/tree/master/src/examples/java "Java examples")

Examples must be run from a distro. First install the distro, then cd to the examples/java directory.

Then read the README there.

### Ruby

Ruby examples are [here] (https://github.com/purplefox/node.x/tree/master/src/examples/ruby "Ruby examples")

Examples must be run from a distro. First install the distro, then cd to the examples/ruby directory.

Then read the README there.