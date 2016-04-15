One of my ideas, which turned out not to be a great one was to get rid of the eventBus.

I even attempted it. The issue with the event bus is that it is the central nervous system of Vertx (and for now Conekt).


```java
public class NetSocketImpl extends ConnectionBase implements NetSocket {


    private final String writeHandlerID;
    private final MessageConsumer registration;

...
     //constructor


        Handler<Message<Buffer>> writeHandler = msg -> write(msg.body());

        registration = vertx.eventBus().<Buffer>localConsumer(writeHandlerID).handler(writeHandler);

    @Override
    protected synchronized void handleClosed() {
        checkContext();
        if (endHandler != null) {
            endHandler.handle(null);
        }
        super.handleClosed();
        if (vertx.eventBus() != null) {
            registration.unregister();
        }
    }


    @Override
    public NetSocket write(Buffer data) {
        ByteBuf buf = data.getByteBuf();
        write(buf);
        return this;
    }



    private void write(ByteBuf buff) {
        reportBytesWritten(buff.readableBytes());
        writeFuture = super.writeToChannel(buff);
    }
```

A write up on low level NetSocketImpl, VertxNetHandler, and the eventBus would be good before I do much more refactoring.

Something I find that bothers me a bit... private Handler<Void> endHandler
The concept of Handler<Void> per se. 

You have

```java
    private Handler<Buffer> dataHandler;
    private Handler<Void> endHandler;

...
public abstract class ConnectionBase { //base class
...
    protected Handler<Throwable> exceptionHandler;
    protected Handler<Void> closeHandler;
```

I am thinking about making using a stream of some sort. Perhaps Reakt. :)
```java
Stream<Buffer> stream;
```