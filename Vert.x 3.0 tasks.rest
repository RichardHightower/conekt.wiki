# Vert.x 3.0 Project Plan (after meeting)

# Tasks

1. Development tasks

    1. Core development               
        3. Event Bus
            1. Event bus encryption - 4  - leave to 3.1
            2. Event bus wildcards - 4 - leave to 3.1
            3. Event bus flow control - 3
        4. Supervisors - 2 - leave to 3.1
        5. Metrics - remaining tasks:
           1. Finish README
           2. Eventbus listener
           3. Better metrics
        6. Add OSGI meta data to Vert.x jars - 1
        7. Local shared data needs to be improved - need keys() and values() on map and some kind of shared set...
        8. Net - 2    
            1. NetSocket flushing - it should be possible to explicitly control this - leave to 3.1
            2. Sendfile variant which takes offset into file. - leave to 3.1
        9. Http - 2
            3. Limit number of requests in HttpClient waiter queue (see PR)
            4. Acceptor pause issue needs to be fixed
        
       16. In source documentation - 1
            1. Complete all docs using asciidoc / asciidoclet
            2. Find a way to abstract out inline examples so other languages can add their own versions
            3. Add note to non thread safe objects that they are not thread safe and a full memory barrier is
               required if they are used by multiple threads.
            4. Consider preparsing the asciidoc to html in source jar.
            5. apiviz for diagrams        
            
    2. Code generation
        1. Create guide to codegen - how to create a new language implementation
        3. Remaining tests
            1. Test all helper methods
            2. Test actual genAndApply methods
            3. Add tests for ReferencedOptionsTypes
    3. General development tasks    
        1. Run findbugs
        2. Run code coverage
        3. Better parameter checking (null, illegal arguments) throughout all code
    4. Language implementations (other than Java) - including template, tests, inline examples and documentation.
        1. JavaScript
            2. Consider classloading - if verticle access Java object make sure classloader isolation works - not sure if this is possible
            5. Fix Nashorn debugging when reentering JavaScript via a handler
            7. Allow loading JS modules from file system / NPM dirs
            8. config and env should be available in JS verticle script
        2. Groovy
        3. Ruby
        4. Python
        5. Scala
        6. Clojure
        7. Ceylon
    5. Code generation applications
        1. Java
            1. Generate RxJava core API wrappers      
        2. JavaScript
            1. Make sure Java Exceptions are converted before passing back as returns or through handlers
            2. Need to implement forEach on generated JavaScript MultiMap
            3. Complete JSDoc generation            
            5. Consider generating Rx wrappers, or similar
            6. IndexGetter and IndexSetter
        3. Scala
            1. Generate Scala promises core API wrapper
            2. Generate RxScala core API wrapper
        4. Possibly improve event bus proxies by using codegen not java.lang.reflect.Proxy
        5. Generate client side proxies to verticles (e.g. vertxbus.js)
        6. Ceylon
            1. Generate Ceylon core api wrapper using ceylon.promise and ceylon.rx
        
        
    5. Ext development (stack) 
        1. Metrics verticle - consumes stats from core objects and exposes them via JMX etc - 1
        3. IoS native event bus client
        4. Android native event bus client
        5. Databases 
            1. MongoDB
            2. Async MySQL/Postgres
            3. JDBC - pre-exists
        6. Redis
        8. JCA adaptor for event bus
        9. Messaging interop
            1. AMQP client adaptor
            2. JMS client adaptor
            5. Embed HornetQ in verticle for reliable messaging
        10. Auth verticle
            1. Pac4J https://github.com/pac4j/vertx-pac4j
            2. Apache Shiro
        11. Email - async SMTP + IMAP
        12. IoT
            1. MQTT
            2. CoAP
        14. Push notifications - Aerogear
            1. GCM
            2. APNS
        15. Alternative cluster managers
            1. Infinispan - benchmark with infinispan
        16. RouteMatcher
        24. Elastic search?
        25. WorkQueues
        27. CRaSH
        29. Webserver
            1. Native support for [WebJars](http://www.webjars.org) to easily serve web assets
        31. Http helpers:  Consider extensible entity types (serializer/deserializer) with out of the box types (binary/json/form/fileupload) / need to see how it fits with polyglot as languages have different representation for objects (like json
        32. REST. CORS
        33. Event bus wire protocol gateway - if we expose event bus protocol this would allow any non Vert.x platform to communicate with any Vert.x verticle on the event bus - if we combine this with codegen then we can also provide idiomatic rich APIs in non Vert.x code too
        34. Infinispan Client (?)
        35. Eventbus WAN bridge
        36. Reactive streams - add TCK to test suite
        

3. Fabric8 integration - investigate and document using Fabric8 for
    1. Monitoring JMX emitted from Vert.x instances
    2. Provisioning / starting / stopping instances
4. IDE integration / tooling
    1. Allow to develop and run verticles instantly in Java, JS, Groovy etc
5. Stress tests / Soak tests
6. Performance tuning 
    1. Write benchmarks
    2. Run on dedicated perf machines
7. Continuous integration
    1. Make sure all projects are set up on CI
8. Web-site
    1. New web-site
8. Docker
9. Other Documentation
    1. Vert.x 2 -> 3 migration guide
    2. Getting started guide
    3. Installation guide
    4. Overview guide (Vert.x concepts)
    5. Clustering / Networking troubleshooting guide
    6. Performance tuning guide
    7. Cookbook - list of "How do I do that" things. (Smaller than blueprints)
    8. Tutorials - for each blueprint (and maybe other cases like helloworld etc) provide step by step tutorial.
    9. Page in docs comparing Vert.x to "similar" frameworks. Akka, Ratpack, Netty, Reactor, etc
10. Examples and blue-prints
    1. Simple code examples
    2. Simple Maven project example
    3. Simple Gradle project example     
    4. Blueprints
        1. Real-time web app with database
        2. REST web app
        3. Mobile app
12. Marketing
    1. Twitter
    2. Articles, DZone, Blogs etc
13. Language resolvers -allow custom resolvers to get language files from places other than classpath, e.g. filesystem, npm, rubygems
14. Look at Lazybones, Jhipster, yeoman etc for generating Vert.x projects
    
