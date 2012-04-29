## Building

How to build vert.x from source.

**If you want a stable release, use a binary distribution, or build from source using a tag from one of our official releases. If you build from master absolutely zero guarantees are made as to whether the code will work or not. master is for the state of the latest development, it is NOT supposed to be stable**

First clone the repository:

`git clone git@github.com:purplefox/vert.x.git`

Then checkout the tag you want (you can list them with `git tag -l`)

`git checkout <tag_name>`

(Omit the checkout if you are brave and want to build from master)

### Pre-requisites

* Operating system: vert.x currently runs on Linux and OSX. If you're on Windows, create a Linux virtual machine using your favourite virtualisation software and use that.
* Apache ant - This is the build tool currently used. Make sure the ant bin directory is on your PATH.
* JDK, version 1.7.0 or later. You can use OpenJDK or the official Oracle JDK. Make sure the JDK bin directory is on your PATH.
* Jruby is installed and JRUBY_HOME is set.
* Yard, for building the Ruby API documentation. To install yard `jruby -S gem install rdiscount` followed by `jruby -S gem install yard`.
* The gem json is installed (`jruby -S gem install json`).


### Ant build

#### To build the core (embeddable) jar

From root directory `ant jar-core`

#### To build the platform jar

From root directory `ant jar-platform`

#### To build a full distro

From root directory `ant dist`

The distro tar.gz will be created in the `target` directory

Once you have the distro, follow the instructions on the [website](http://purplefox.github.com/vert.x/) for installing it.

#### To build docs

* To build javadoc: `ant javadoc`
* To build Ruby yard docs: `ant yardoc`

#### To run tests

(Please make sure your umask is set to 0022 before running tests)

* To run all tests: `ant tests`

You will need a MongoDB instance running locally and a mailer (use sendmail) running on localhost:25

* To run a single test: `ant test-one -Dtest.name=<test_name>`

### Gradle build

You can run Gradle by using `./gradlew`. It will automatically downloads the correct version of Gradle to work with this build.

Under Windows, use `gradlew`.

The results of the build are always located under the `build` directory.

#### To build the core (embeddable) jar

From root directory: `./gradlew jarCore`

#### To build the platform jar

From root directory `./gradlew jar`

#### To run tests

(Please make sure your umask is set to 0022 before running tests)

* To run all tests: `./gradlew test`

You will need a MongoDB instance running locally and a mailer (use sendmail) running on localhost:25

* To run a single test: `./gradlew -Dtest.single=<test name> test`. <test name> can take various form. For instance:
** SomeTestName
** *JavaTest

#### To build a full distro

From root directory run `./gradlew dist`

The distro tar gz will be created in the `build/distributions` directory.

Alternatively, you can generate a zip with `./gradlew zipDist`

Once you have the distro, follow the instructions on the [website](http://purplefox.github.com/vert.x/) for installing it.

#### To sync a distribution to a local folder

If you need to work on a dev vert.x distribution, you can define an environment variable called `VERTX_HOME` which points to local folder and run `./gradlew install`. It will sync the files from the distribution to the folder, just as if you had installed it by hand.

