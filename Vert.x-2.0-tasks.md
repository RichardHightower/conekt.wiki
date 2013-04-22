# Changes in main project

## Module system / Classloader changes - Tim F

### Classloader refactoring - DONE

* Each module/verticle type has its own classloader, not a classloader per instance
* See Vert.x 2.0 plan for more information

### Language modules refactoring - DONE

* Move language implementations out of the main project

### Module system refactoring - DONE

* Vert.x modules can now live in any "Maven-style" repo (e.g. Maven central, SonaType Nexus)
* Also support the old repo
* Also support bintray
* Users can specify list of repos

### Nested modules - DONE

### Modules marked as "system" - DONE

### Modules marked as "resident" - DONE

### Vert.x core versioning

### New mod.json fields including:

  * description
  * keywords (for searching)
  * project url (e.g. to gihub repo)
  * license
  * Author/Website/Affiliation
  * Dependencies (if I deploy another module in my code without including it with 'includes', so you can
     easily install these modules before starting the app in an offline environment and then missing
     these deployments)

### Coffescript compiler - currently creating one instance per verticle

### Multi-threaded verticles - DONE

### Repository prefix when deploying or including modules - DONE

###  Run a module as a zip file - DONE

### Lang module API docs

### What to do with the current vertx-examples? Move out of core?


##  Extended vertx command line tools

   e.g.

   * vertx package-deps to package up module including all deps
   * vertx create-project


## Review and improvements to core API including:

* Improvements to HTTP client
* Flow control on event bus - Tim F
* Allow receipt and return of messages of different type on event bus
* Ability to get client IP address in TCP/HTTP
* Refactoring of AsyncResult and done handlers - Tim F

## Upgrade to Netty 4 - Norman M

## Upgrade SockJS - Tim F - DONE

## Extension of SharedData to a cluster

# IDE integration

## Eclipse IDE and IntelliJ IDEA plugins.

Not being a heavy IDE user (I use it mainly for editing) I'm not really sure what these would do other than

   * Create a new Vert.x project
   * Run tests in IDE

Someone please fill in the blanks here

# Module Registry site - Joern?

A web site (written using Vert.x of course) running on, e.g. OpenShift where the Vert.x community can register modules. Other users can then list or search on them and find out the urls of where they live so they can use them.

# Documentation

Review and refactoring of current documentation including rewrite and extension of current modules manual

# Maven/Gradle integration - Pid

- Gradle helps to automate the build (if you would want to use vert.x in a larger project -> automation is trump)
- It manages the classpaths, dependencies, project structure, integration and unit tests as well as possible deployments (doing this manually doesnt make sense)
- Additionally it has plugins for IntelliJ that can jumpstart project generation and development in IDEA/Eclipse

Someone please fill in the blanks here.

# Management - Pid

Management console allowing user to

* View currently running Vert.x processes

* Drill down into them and see various stats

* Start/stop servers
 
* etc

# Spring Integration

# Modules

New or improved modules in time for the Vert.x 2.0 release

## Scala lang module - Pid

## Clojure lang module

## DynJS lang module - BMW / Lance B - DONE

## Node.js compatibility layer - Lance B

## Promises / Deferred API - Daryl

   for composing async operations

## Refactored JDBC module - Tim Y

   this can take advantage of the new Multi-threaded modules

## Improved, async, redis module - Paulo Lopes - DONE

* 100% async client
* research https://github.com/spullara/redis-protocol

## Improved AMQP module

## Improved, async, MongoDB module

## HA support

   (Erlang style supervisor model)

## Express style web framework with templating (?)

# Dual/Triple build

Maven and (possibly) Ant/Ivy build for those who don't get on with Gradle

# Continuous Integration

Cloudbees - DONE