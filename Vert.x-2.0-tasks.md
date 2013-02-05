# Changes in main project

## Module system / Classloader changes

### Nested modules

### Modules marked as "system"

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

### Multi-threaded verticles

### Repository prefix when deploying or including modules

###  Run a module as a zip file

### Lang module API docs

### What to do with the current vertx-examples? Move out of core?


##  Extended vertx command line tools

   e.g.

   * vertx package-deps to package up module including all deps
   * vertx create-project


## Review and improvements to core API including:

### Improvements to HTTP client
### Flow control on event bus
### Ability to get client IP address in TCP/HTTP

## Upgrade to Netty 4

## Extension of SharedData to a cluster

# IDE integration

## Eclipse IDE and IntelliJ IDEA plugins.

Not being a heavy IDE user (I use it mainly for editing) I'm not really sure what these would do other than

   * Create a new Vert.x project
   * Run tests in IDE

Someone please fill in the blanks here