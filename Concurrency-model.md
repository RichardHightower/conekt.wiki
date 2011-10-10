# The node.x concurrency model

Node.x uses the *multi-reactor* model.

This is like the reactor model, but instead of having just one event loop in your application you can have multiple - usually one for each core.

One of the advantages of the "traditional" reactor model is that you don't have worry about locking or concurrency issues such as race conditions since there's only one thread executing your code. Writing your code to be thread-safe is error-prone and difficult, it's best avoided if possible.

However, a serious drawback of the traditional reactor model is your application will utilise, at most, a single core on your multi-core server at any one time. If you have a 32 core server that means you have to spin up 32 instances of your application in order to scale it. If your application has state you then have to dump it all in a centralised database, or find some other tricky way of maintaining state by sending messages between your processes.

Node.x supports multiple event loops per process, so you can scale up with a single OS process to utilise all cores.

Internally node.x partitions your code into "contexts". These are islands of code which node.x guarantees will always be executed by the same event loop. This means you can write all your code as single threaded and not have to worry about locking or race conditions.

With node.x you get the advantages of not having to worry about concurrency without the scalability drawbacks of a traditional single reactor model.

## Sharing state

Node.x allows you to share 



