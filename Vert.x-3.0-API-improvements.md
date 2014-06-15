This page lists proposed API improvements for Vert.x 3.0

## Remove the Platform API - DONE

* Remove the Container and PlatformManager APIs
* Migrate the deployVerticle functionality to the Vertx class

## Isolate verticles via groups - DONE

Allow to create isolation groups, e.g.

    IsolationGroup group = vertx.getIsolationGroup("somename");

    vertx.deployVerticle(verticleClassName, group);

group would be optional

## Use of builder classes - TIM

Use Builder classes for configuring NetClient, NetServer, HttpServer and HttpClient, this allows the actual Server/Client classes to be immutable:

e.g.

    NetServerBuilder builder = vertx.createNetServerBuilder();

    builder.setSSL(true).setKeyStorePath("server-keystore.jks").setKeyStorePassword("wibble");

    NetServer server = builder.build();

    //The NetServer instance is now immutable

    server.listen("foo.com", 1234);

## Improved registration API for event bus - NICK

EventBus registerHandler methods should return a registration so users don't have to maintain references to both the address and the handler in order to unregister

e.g.

    Registration reg = eventBus.registerHandler("foo", handler);
    reg.unregister(); // To unregister

## Event bus serialization - NICK

Allow custom serializers to be specified at the event bus?

## Event bus message meta data

Allow meta data (headers) to be specified on messages

## HttpClient improvements - TIM

* HttpClient instances should not be tied to a specific host/port
* Lose exceptionHandler - instead exceptions should always be reported via an Handler<AsyncResult> or HttpClientRequest.exceptionHandler

## JSON API improvements

## Buffer / Netty related changes

* Expose a flush() method on NetSocket and allow the socket not to flush each time
* Provide a slice() method on Buffer
* Allow thread pools to be exposed so that driver writers can reuse them

## Remove system properties

And allow everything to be configured explicitly

## SSL configuration improvements

Allow to specify cipher suites.
Let certificates be specified as strings as well as Java key stores.
