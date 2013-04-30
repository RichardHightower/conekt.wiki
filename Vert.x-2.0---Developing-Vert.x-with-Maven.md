# Developing Vert.x modules with Maven

In this HOWTO we'll show you how to develop a Vert.x project using Maven.

# Generate the project

Vert.x provides a Maven Archetype that can generate an example Vert.x Maven project for you. You can then edit and adapt that project to develop your Vert.x module.

To generate a project type the following at the command line, in your projects root directory:

    mvn archetype:generate -Dfilter=io.vertx:

If the archetype you want is not yet in Maven Central, but in `oss.sonatype` (for example), you use the following command line:

    mvn archetype:generate -Dfilter=io.vertx: -DarchetypeCatalog=http://oss.sonatype.org/content/repositories/snapshots/archetype-catalog.xml

This will search for any artifacts with group id `io.vertx` and interactively prompt you as to which one you want.

You'll also be prompted for:

* `groupId`. This is the `groupId` for the project that we're going to generate, e.g. `com.mycompany`.
* `artifactId`. This the `artifactId` for the project that we're going to generate, e.g. `my-vertx-module`.
* `version`. This is the `version` for the project that we're going to generate, e.g. `2.0`, or `0.1-SNAPSHOT`.

If you prefer you can specify these parameters on the command line, for example:

    mvn archetype:generate -Dfilter=io.vertx: -DgroupId=com.mycompany -DartifactId=my-vertx-module -Dversion=0.1-SNAPSHOT

A directory with a name corresponding to `artifactId` will be created for you, with the example project in it. Let's go into it:

    cd my-vertx-module

It's a functioning Maven project which creates a working Vert.x module. So you can do all the normal Maven stuff, for example, try:

    mvn install

This builds, tests and installs the module in your local Maven repository.

# Setup your IDE

You can use the `idea` and `eclipse` goals to create IDE projects from your Maven project, for example

    mvn idea:idea

Or

    mvn eclipse:eclipse

Once the IDE files have been created you can open the project in your IDE.

> "You may have to tell your IDE to use Java source compatibility level of Java 7, as Maven seems to default to Java 5 (!)"

# The structure of the project

The project builds a single Vert.x module. If you have multiple Vert.x modules in your application you should create a different Maven project for each one.

It's highly recommended you read the Vert.x main manual and the Vert.x module manual so you understand the basics of Vert.x and modules before starting out.

The outputs of the project are:

* The Vert.x module
* A jar that corresponds to the module. This is useful when you have another project which depends on the classes from your module, as it allows you to add it as a Maven dependency to your other project.

The outputs are created in the `target` directory as normal after being packaged.

## The module

All Vert.x modules contain a `mod.json` descriptor. This a file containing some json which describes the module. Amongst other things it usually contains a `main` field.
This tells Vert.x what to run when the module is deployed.

The `mod.json` file is in the `src/main/resources` directory of the project. Any files in this directory are copied to the root of the module during packaging.

The thing that is run is called a `Verticle`. A `Verticle` can be written in any of the languages that Vert.x supports. In this case we have a simple Java Verticle called `PingVerticle`. You can see the source for that in the `src/main/java` sub tree of the project.

The verticle has a `start()` method which is called when the verticle is deployed. In the `start()` method the verticle simply registers a handler on the event bus against address `ping-address`. The handler
will be called when a message is received at that address. When a message is received the verticle simply replies to the `ping!` with a `pong!`. 

If you'd rather write your main verticle in another language, or mix and match a few verticles with different languages in the module, that's fine. Just create the verticles for your scripting languages in the `src\main\resources` directory and they'll be copied into your module. 

## The tests

The rest of the stuff in the example project is a set of example tests.

### Unit tests

Unit tests are tests that run outside the Vert.x container and which work with your module's Java classes directly. They go in `src\test\unit`.

Unit tests are run by Maven after the source is compiled but before the module is packaged.

### Integration tests

We define integration tests here to mean Vert.x tests that are run in the Vert.x container. We provide a custom JUnit test runner which auto-magically takes your tests, starts up a Vert.x container, runs your test in it, and then reports the test results back, all as if the tests had been run locally as normal Junit tests.

You can even write your tests in JavaScript, Groovy, Ruby or Python and still use the familiar JUnit Assert API.

There are example integration tests for each language in the example project. If you are not interested in writing tests in different languages you can safely delete the files you're not interested in.

#### Java integration tests

The example Java integration tests are in `src\test\java\com\mycompany\integration\java`

Java integration tests subclass `TestVerticle` - after all, it's just run inside the Vert.x container as a verticle. Then you just add standard JUnit test methods to it as normal, annotated with `@Test`.

Vert.x integration tests are asynchronous so they won't necessarily have finished until after the test method completes, therefore to signal that the test has completed you should call the method `VertxAssert.testComplete()` at the end.

If your test deploys other verticles you can also assert from there and call `testComplete` from there too.

#### JavaScript integration tests

The example Java integration tests are in `src\test\resources\integration_tests\javascript`

The class in `src\test\java\com\mycompany\integration\javascript` is just a stub class that tells JUnit where the real JavaScript tests are. You can safely ignore it.

#### Ruby integration tests

The example Java integration tests are in `src\test\resources\integration_tests\ruby`

The class in `src\test\java\com\mycompany\integration\ruby` is just a stub class that tells JUnit where the real Ruby tests are. You can safely ignore it.

#### Groovy integration tests

The example Java integration tests are in `src\test\resources\integration_tests\groovy`

The class in `src\test\java\com\mycompany\integration\groovy` is just a stub class that tells JUnit where the real Groovy tests are. You can safely ignore it.

#### Python integration tests

The example Java integration tests are in `src\test\resources\integration_tests\python`

The class in `src\test\java\com\mycompany\integration\python` is just a stub class that tells JUnit where the real Python tests are. You can safely ignore it.

#### Run tests in your IDE

Make sure you've built the module once on the command line using:

    mvn package

This is because when running tests, Vert.x looks for the module in the `target/mods` directory so it can run it.

Then just open the folder `src\test\java\com\mycompany\integration` in your IDE and right click it and chose to run all tests as JUnit tests (how this is done depends on your IDE). Or you can select individual test classes.

Now you can change your code and re-run the tests and Vert.x will pick up the changes without you having to do `mvn package` again.

You can set breakpoints in your Java code as normal, and debug into your verticle code.



