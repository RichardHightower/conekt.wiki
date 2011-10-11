# The vert.x concurrency model

vert.x uses the *multi-reactor* pattern.

This is like the [reactor] (http://en.wikipedia.org/wiki/Reactor_pattern) pattern, but instead of having just one event loop in your application you can have multiple - usually one for each core.

One of the advantages of the traditional reactor pattern is that you don't have worry about locking or concurrency issues such as race conditions since there's only one thread executing your code. Writing your code to be thread-safe is error-prone and difficult, it's best avoided if possible, so this is a big win.

However, a serious drawback of the traditional reactor model is your application will utilise, at most, a single core on your multi-core server at any one time. If you have a 32 core server that means you have to spin up 32 instances of your application in order to scale it. If your application has state you then have to dump it all in a centralised database, or find some other tricky way of maintaining state by sending messages between your processes.

vert.x supports multiple event loops per process, so you can scale up with a single OS process to utilise all cores.

Internally vert.x partitions your code into *contexts*. These are islands of code which vert.x guarantees will always be executed by the same event loop. This means you can write all your code as single threaded and not have to worry about locking or race conditions. A context usually corresponds to something like a TCP connection.

With vert.x you get the advantages of not having to worry about concurrency but without the scalability drawbacks of a traditional single reactor model.

## Sharing state and sending messages

For some stateless applications, contexts never need to communicate or share state. But most applications aren't stateless.

vert.x provides two ways for contexts to share information:

* Message sending. You can send messages in from one context to another in a concurrency safe way. Messages will always be received on the event loop of the context that is receiving it. If you think of contexts as actors, this resembles the [actor model] (http://en.wikipedia.org/wiki/Actor_model).

* Safe shared state. Message sending is great for some types of applications - especially those which involve streams of data, but it's not a great fit for others. A canonical example would be a shared cache of data. This is very hard to model in an efficient way using an actor type model. For use-cases where shared data would be more appropriate, vert.x provides some concurrency safe data structures (map, set etc) which can be safely shared between contexts. vert.x only allows immutable objects to be inserted in shared data structures.

Unlike some frameworks, vert.x doesn't force you to *always* use actors, or to *always* use shared data structures. It recognises that there are no silver bullets and the best approach depends on your application. vert.x lets you choose and then do it in a *safe* way.



