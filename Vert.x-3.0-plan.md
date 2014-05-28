# Initial major tasks (groundwork)

## Remove Vert.x platform

* Migrate HA to Vert.x core
* Migrate Classloader isolation to Vert.x core
* Migrate auto-redeploy to verticles
* Provide new SPI for new language support

## Code generation tool

Create a code generation tool e.g. using http://www.stringtemplate.org/ and javax.lang.model

This tool will enable us to write templates that:

* Generate other language shims (e.g. JavaScript, Groovy, Scala, etc) for our core APIs. This will enable us to concentrate on the core APIs and not spend a lot of effort manually keeping other language APIs up to date).
* Generate alternative core APIs from our core APIs, e.g. exposing RxJava observables or Java 8 CompletableFuture
* Possibly generate client side APIs for our server side APIs, e.g. generating vertxbus.js instead of manually keeping it up to date.
* Possibly generating proxies for various modules (e.g. Database persistor)

## Refactor main project to use Maven

Structure project as parent project with multiple child projects. We can split what is now all Vert.x core into multiple sub projects, and produce different jars from them.

A lot of what is now separate modules can then move in as child projects too.


# Other tasks (once groundwork is complete)

## Simplify cluster configuration

Hide cluster.xml and configure cluster manager through consistent api

## Event bus encryption

Allow all event bus traffic to be encrypted (including both cluster manager + Vert.x)

## Wildcards on eventbus

Support wildcards on addresses using Eventbus

## Supervisor-style hierarchies

Support Erlang-style supervisor hierarchies for resilience

## Allow verticle access to deploymentID

Verticles should be able to see their deploymendID

## Event bus flow control

Event bus should have built in flow control (like using ReadStream and WriteStream)

## Reactive streams support

Support [reactive streams API](http://www.reactive-streams.org/) (also related to event bus flow control)

## Disallow Vert.x API to be used from wrong thread

Check that user is on correct context when accessing any Vert.x API. By default prohibit access from non context thread (e.g. basic embedding), allow switch to be set to allow this if required.

## Less use of System properties and environment variables

Make relevant objects programmatically configurable and not rely on sys props so much

## Core objects should produce events

Many core objects should produce events and emit them to event bus so they can picked up by monitoring verticle

## Monitoring verticle

Event bus verticle that takes events from event bus and exposes them via JMX (for example)

## Server management 

Provide API and UI to manage servers farm including

* Starting / Stopping servers
* Deploying / undeploying verticles on servers
* Migrating verticles from one node to another
* Viewing exceptions / logs from nodes

## Better SSL API

Better, more easily configurable SSL API, allowing cipher suites to be specified

## Improved, refactored JSON AIP

## Distributed Map

New APIs for distributed map functionality

## Expose simple wire protocol for event bus

To allow clients written in other languages (e.g. C++) to communicate.

It is currently possible to do this using websockets and the SockJS bridge, but this could be made simpler

## Android and IoS native Vert.x event bus clients

## Add OSGI meta data

Add OSGI meta-data to the manifest of Vert.x jars and any jars created by standard Vert.x projects.

This allows them to be used in something like Karaf, so we can set that up to watch Maven local and respond to redeployment of new jars.

## Refactor tests

Custom test framework is probably unnecessary - all tests can run embedded. But we need a better way of running async tests than the current Junit API.

## New Maven archetype

New, vastly simplified Maven archetype can be created, as Vert.x platform is gone

## New Gradle template

New, vastly simplified Gradle template

## Migrate official modules as sub projects in main project

What are now official modules (and some non official ones), and some don't exist yet, should exist as sub projects under the main project too. We should allow users to build a full, useful stack using these official verticles. These should include:

Priority 1:

* MongoDB
* JDBC
* Postgres/MySQL
* Redis
* AMQP
* JMS
* JCA adaptor
* Email (SMTP + IMAP)
* Work queues
* Auth
* Templating? Or just standardise on use of Yoke?

Priority 2

* REST?
* MQTT
* CoAP
* Push notifications
* Twitter
* Facebook

## Provide a set of blueprints (i.e. example apps) for how to create different types of apps using Vert.x, including

* "real-time" web-app
* REST style web-app

etc

## New web-site

## Refactor docs

## Refactor examples

## Migration guide

From Vert.x 2.x to 3.0

## Clustering / Network trouble shooting guide

For people having trouble getting clustering to work, including

* Configuring cluster.xml (tcp and udp)
* cluster-host and cluster-port
* firewalls

## Code coverage

Do a gap analysis of tests.
Run code coverage reports and make sure everything is tested.

## Run findbugs

And correct accordingly