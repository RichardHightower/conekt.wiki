# Module System / Class loader changes

## Classloaders

Now, module classes will be loaded just once - each module type will have its own classloader. Not one classloader for each module instance.

Module classloaders will be arranged in a directed graph where each classloader has at least one parent.

The parents of any particular module classloader are:

a) The classloader of the module that deployed it OR the Vert.x app classloader if it is a top level module
b) The classloaders of any modules that it includes (via the module include mechanism).

When loading a class by a module, first we try the modules own classloader then if not found we try the modules parents using a bread-first search.

Since the parent classloader of top level modules will be the Vert.x app classloader this means you will be able to add jars and classes to the Vert.x classpath if they are used by many different modules in your app. However this will be frowned upon because it breaks the module encapsulation.


## Nested modules

It's recognised that it would be useful for many deployments - especially in a strictly controlled ops environment to be able to package up an entire Vert.x application, including all modules that it depends on into a self contained unit that could be deployed on a server and run without having to install any dependencies at run-time.

To this, the user will package the application is a Vert.x module in the standard way, with a controlling Verticle (e.g. app.js) as the main verticle. The module will contain any other verticles and resources as per normal.

We will also allow a module to contain its own 'mods' directory which will contain any 3rd party modules that the application relies on. 

We will change the module search path so that at run-time when looking for a module, Vert.x first looks in any module 'mods' dir and loads modules from there if found.

We will also augment the vertx command so you can run a module zip file directly, e.g.

vertx run mymodule.zip

Would automatically install (to local mods) and vertx runmod a zip file which contains a valid vertx module.

## Language runtime instances.

Language runtime instances such as JRuby, Rhino, Jython etc can have a large RAM overhead. In Vert.x 1.x each Verticle instance had it's own instance of the runtime which reduces the number of verticle instances that can be deployed, and can cause issues such as permgen exhaustion.

In Vert.x 2.0 will have only one instance of the runtime per module type, not per module instance. So we'll have a 1-1 cardinality between classloader and runtime instance.

This should improve scalability and start-up time. The down-side is module instances of a specific module type won't be completely isolated.

## Maven repository

We should look at setting up a Nexus instance to host the Vert.x public module repo.

This would allow users to manage the process of publishing modules themselves instead of having to go through the core project.

Vert.x would simply look at that repo instead of the current public repo and pull modules from there

Modules could be pushed to the Nexus repo as simple mod.zip files with a corresponding pom.xml

For users that are Maven averse (like myself) we can provide a command line tool takes a Vert.x module and constructs the pom.xml and whatever else is needed to make it a valid Maven deployment artifact. This means users won't have to worry about creating it manually, which is great since the vast majority of it is redundant to Vert.x

## Module core version.

Modules should be tied to a specific version of core, so we don't get weird errors when someone tries to use an module with an incompatible version of core.


# Maven and Gradle integration

We need Maven and Gradle tasks for

I) Creating a "best-practice" Vert.x new project
II) Assembling a Vert.x module given the "best-practice" layout.

Some community members have already done some work in this area - we should look at bringing that work into Vert.x project proper.

I suggest using standard Maven/Gradle conventions for source layout.

I suggest best practice for constructing a Vert.x application should be:

At least one module which has an application starter Verticle (e.g. App.js, App.Groovy etc) which deploys and co-ordinates all other verticles and 3rd party modules which are used by the application.

Larger Vert.x applications may be composed of multiple user modules, but we should probably model each module as a single standard Maven/Gradle subproject.

In the build we should have a configurable parameter which determines whether when a module is built, the modules on which it depends are pulled in as nested modules or not. This should be easily configurable by the user.

III) Running a module

Maven/Gradle tasks for running a module (which call vertx run)

Pid: Gradle work underway at vert-x/gradle-plugin, I will init a vert-x/maven-plugin project as a placeholder, pending activity/contributions.

# Simpler ways to run tests in-container

Pid has some JUnit annotations for Java - this is great.

We need some solution for non-Java languages too.

# Management & monitoring

We need to ability to do the following on running production instances

I) See all instances running) See stats for all instances
II) Start/Stop/Restart instances
III) Deploy to a server?
IV) Nice management GUI (web based) to do all this.

To do III) and IV) We'll need some kind of daemon running on the production servers (perhaps another Vert.x instance?)

Pid: I propose a management-agent module that listens on event bus for instructions & publishes metrics collected locally.

# Multi-threaded workers

Writing some kinds of worker verticles that use traditional Java APIs such as JDBC is quite awkward since worker verticles are single threaded. It would be much simpler to be able to write a multi-threaded worker verticle which managed a JDBC pool directly. A multi-threaded verticle could receive messages on the same handler instance concurrently.

This wouldn't be commonly used and wouldn't be the default, but would be very useful in writing plugin modules for stuff like JDBC, other database stuff, mailers etc. 

# Separate language support out into modules

This means users only download and install those language impls that they need. It also makes it easier for users to provide their own language implementations as modules, thus devolving centralised responsibility for new language support.

# HA support.

We need to implement some kind of supervisor pattern for detecting failure and stopping/starting modules (Erlang style)

# Various other smaller stuff including:

* Some improvements to the core API, e.g. HttpClient
* Upgrade to latest version of SockJS
* Upgrade to Netty 4
* Various github issues need to be solved

# Promises/Deferred APIs

I spent some days looking into the feasibility of using co-routines/continuations on top of the core async API in order to provide an alternative direct-style programming model.

Unfortunately I don't think this is going to be possible. I looked at both JavaFlow and Kilim but they don't fit well with the Vert.x model where there's a lot of user code and 3rd party libraries in the path that needs to have its bytecode rewritten. This makes it unfeasible.

I also looked at Lukas Stadler's MLVM coroutine patch. I think this is the future for the JVM but it's a long way off getting into a stock JVM.

So for now, if we want to help users deal with an async API the best thing we can do is provide (or point to) libraries that allow them to compose their asynchronous flows in more easy to comprehend ways.

For Java we should look at either providing our own promises/deferreds API but also look at what's out there already in case we can use something or adapt something.

For JavaScript there are already solutions such as kaolan's async. We should look at recommending/integrating something like that.

For other languages likewise.

But we need a story with some documentation and guidance about what we recommend in this area.

# Shared Data Improvements

Look at extending shared data using distributed map across the cluster
