## Building

How to build vert.x from source.

First clone the repository:
`git clone git@github.com:purplefox/vert.x.git`

### Pre-requisites

* Operating system: vert.x currently runs on Linux and OSX. If you're on Windows, create a Linux virtual machine using your favourite virtualisation software and use that.
* Apache ant - This is the build tool currently used. Make sure the ant bin directory is on your PATH.
* JDK, version 1.7.0 or later. You can use OpenJDK or the official Oracle JDK. Make sure the JDK bin directory is on your PATH.
* Jruby is installed and JRUBY_HOME is set.
* Yard, for building the Ruby API documentation. To install yard `jruby -S gem install rdiscount` followed by `jruby -S gem install yard`.
* The gem json is installed ('jruby -S gem install json').

### To build the core (embeddable) jar

From root directory `ant jar-core`

### To build the platform jar

From root directory `ant jar-platform`

### To build a full distro

From root directory `ant dist`

The distro tar.gz will be created in the `target` directory

Once you have the distro, follow the instructions on the [website](http://purplefox.github.com/vert.x/) for installing it.

### To build docs

* To build javadoc: `ant javadoc`
* To build Ruby yard docs: `ant yardoc`

### To run tests

(Please make sure your umask is set to 0022 before running tests)

* To run all tests: `ant tests`

You will need a MongoDB instance running locally and a mailer (use sendmail) running on localhost:25

* To run a single test: `ant test-one -Dtest.name=<test_name>`
