# This page lists proposed API improvements for Vert.x 3.0

## Use of builder classes

Use Builder classes for configuring NetClient, NetServer, HttpServer and HttpClient, this allows the actual Server/Client classes to be immutable:

e.g.

    NetServerBuilder builder = vertx.createNetServerBuilder();

    builder.setSSL(true).setKeyStorePath("server-keystore.jks").setKeyStorePassword("wibble");

    NetServer server = builder.build();

    //The NetServer instance is now immutable

    server.listen("foo.com", 1234);