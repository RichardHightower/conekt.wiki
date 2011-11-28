# The vert.x concurrency model

vert.x uses the *multi-reactor* pattern.

This is like the [reactor] (http://en.wikipedia.org/wiki/Reactor_pattern) pattern, but instead of having just one event loop in your application you can have multiple - usually one for each core.

One of the advantages of the traditional reactor pattern is that you don't have worry about locking or concurrency issues such as race conditions since there's only one thread executing your code. Writing your code to be thread-safe is error-prone and difficult, it's best avoided if possible, so this is a big win.

However, a serious drawback of the traditional reactor model is your application will utilise, at most, a single core on your multi-core server at any one time. If you have a 32 core server that means you have to spin up 32 instances of your application in order to scale it. If your application has state you then have to dump it all in a centralised database, or find some other tricky way of maintaining state by sending messages between your processes.

vert.x supports multiple event loops per process, so you can scale up with a single OS process to utilise all cores.

A single vert.x instance can host multiple instances of multiple applications simultaneously. Each application instance is single threaded and is assigned a single event loop. All code in that application instance is always executed by only that event loop. You scale your application by deploying more instances of your application.

With vert.x you get the advantages of not having to worry about concurrency but without the scalability drawbacks of a traditional single reactor model.

## Sharing state and sending messages

For some stateless applications, application instances never need to communicate or share state. But most applications aren't stateless.

vert.x provides two ways for application instances to share information:

* Message sending. You can send messages in from one context to another in a concurrency safe way. Messages will always be received on the event loop of the application instance that is receiving it. If you think of application instances as actors, this resembles the [actor model] (http://en.wikipedia.org/wiki/Actor_model).

* Safe shared state. Message sending is great for some types of applications - especially those which involve streams of data, but it's not a great fit for others. A canonical example would be a shared cache of data. This is very hard to model in an efficient way using an actor type model. For use-cases where shared data would be more appropriate, vert.x provides some concurrency safe data structures (map, set etc) which can be safely shared between application instances. vert.x only allows immutable objects to be inserted in shared data structures.

Unlike some frameworks, vert.x doesn't force you to *always* use actors, or to *always* use shared data structures. It recognises that there are no silver bullets and the best approach depends on your application. vert.x lets you choose and then do it in a *safe* way.



