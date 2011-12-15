# Road-map

It's very hard to know exactly what we're going to be doing too far ahead, but here's a rough road-map. Please note that this is constantly re-factored.

We aim to get a release out every 8 weeks or so. But no guarantees!

## node.x 0.1

*Status: released (10 Oct 2011)*

[The first release was called node.x - the name was changed to vert.x shortly after this release]

*Supported languages: Java and Ruby*

* TCP clients and servers
* SSL clients and servers
* HTTP 1.1 clients and servers. Pooling HTTP client. Sendfile support for high performance serving of static files.
* Websockets - hixie-76 version http://tools.ietf.org/html/draft-hixie-thewebsocketprotocol-76 This one works with Google Chrome version 6 or later. Other versions of the websocket spec will be supported as they get better browser support.
* Buffers - for easy manipulation and passing of data between modules
* File system module - for manipulating/reading/writing data to/from files.
* Concurrency model. All code is always executed by the same event loop. Messages can be passed between event loops in a concurrency-safe way
* Shared data. For sharing data safely between event loops.
* Parse tools. Helper class for parsing protocols.
* STDIO. Asynchronous STDIO.
* Streams. Streams allows a consistent way of reading and writing data between different node.x modules (e.g. HTTP and file system). It contains built in flow control using a Pump to prevent writing too fast to a slow data sink.
* Composition. This allows Deferred actions (i.e. actions that haven't yet been executed) to be composed together into 
parallel or serial asychronous control flows. This will be added to in subsequent releases.
* Timers. Set one-shot or periodic timers to fire and execute code.
* Blocking tasks. Wrap legacy blocking tasks in an async API in an event-loop safe way.
* Redis client. A fully async Redis client.

## vert.x 0.2

*Status: released (15 Dec 2011)*

* Sinatra/Express style resource routing for HTTP requests
* Support for Hybi-08 WebSockets
* Distributed event bus, effectively distributed pub/sub network, allowing vert.x applications on different physical nodes to communicate
* [SockJS](http://sockjs.org) implementation.
* 'App server mode'. vert.x can now run as a standalone server hosting many different application instances, all isolated in their own classloaders
* Partial Groovy support

## vert.x 0.3

* SockJS - event bus bridge. To create a unified client side / server side event bus
* JavaScript support



