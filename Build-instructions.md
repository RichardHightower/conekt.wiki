## Building

How to build vert.x from source.

First clone the repository:
'git clone git@github.com:purplefox/vert.x.git'

### Pre-requisites

* Operating system: vert.x currently runs on Linux and OSX. If you're on Windows, create a Linux virtual machine using your favourite virtualisation software and use that.
* Apache ant - This is the build tool currently used. Make sure the ant bin directory is on your PATH.
* JDK, version 1.7.0 or later. You can use OpenJDK or the official Oracle JDK. Make sure the JDK bin directory is on your PATH.
* JRuby, version 1.6.4 or later. Make sure the JRuby bin directory is on your PATH
* Yard, for building the Ruby API documentation. To install yard 'jruby -S gem install rdiscount' followed by 'jruby -S gem install yard'  
* Groovy. Make sure the Groovy bin directory is on your PATH.   

### To build core

From root directory 'ant'

### To build docs

* To build javadoc: 'ant javadoc'
* To build Ruby yard docs: 'ant yardoc'

### To run tests

(Please make sure your umask is set to 0022 before running tests)

* To run Java tests: 'ant javatests'
* To run Ruby tests: 'ant rubytests'
* To run all tests: 'ant tests'

### To build a distro

From root directory 'ant dist'

The distro tar.gz will be created in the 'target' directory