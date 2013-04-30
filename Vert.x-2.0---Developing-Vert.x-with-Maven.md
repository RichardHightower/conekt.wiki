# Developing Vert.x modules with Maven

In this HOWTO we'll show you how to develop a Vert.x project using Maven.

# Generate the project

Vert.x provides a Maven Archetype that can generate an example Vert.x Maven project for you. You can then edit and adapt that project to develop your Vert.x module.

To generate a project type the following at the command line, in your project's root directory:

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

This builds, tests and installs the module in your local Maven repository, where it can be picked up by other Vert.x modules or projects.

# Configuring the project

# Setup your IDE

You can use the `idea` and `eclipse` goals to create IDE projects from your Maven project, for example

    mvn idea:idea

Or

    mvn eclipse:eclipse

Once the IDE files have been created you can open the project in your IDE.

> "You may have to tell your IDE to use Java source compatibility level of Java 7, as Maven seems to default to Java 5 (!)"

# Next steps

Now you've got the project all set-up and running, it's time to [explore the project](https://github.com/vert-x/vert.x/wiki/Vert.x-2.0---Exploring-the-Example-Project) itself.


