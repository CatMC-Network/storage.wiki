# Redis Usage

This guide explains how to use the Redis features of the Storage library, particularly the annotation-driven publish/subscribe system.

## 1. Initialization

First, create an instance of the `Redis` class. You can do this in two ways:

### With a URI

```java
Redis redis = new Redis("redis://user:password@localhost:6379");
redis.init();
redis.start();
```

### With Host and Port

```java
Redis redis = new Redis("localhost", 6379);
redis.init();
redis.start();
```

## 2. Defining a Packet

Create a class that extends `Packet`. This will be your message format.

```java
public class ChatMessagePacket extends Packet {
    private final String sender;
    private final String message;

    public ChatMessagePacket(String sender, String message) {
        this.sender = sender;
        this.message = message;
    }

    // Getters
}
```

## 3. Creating a Listener

Create a class with a method annotated with `@RedisListener`. The method must have a single parameter, which is the type of packet it should listen for.

```java
public class ChatListener {

    @RedisListener(channel = "chat-messages")
    public void onChatMessage(ChatMessagePacket packet) {
        System.out.println(packet.getSender() + ": " + packet.getMessage());
    }
}
```

Then, register an instance of your listener class:

```java
redis.registerListener(new ChatListener());
```

## 4. Creating a Sender

Create an interface with a method annotated with `@RedisSender`. The method must have a single parameter, which is the type of packet it will send.

```java
public interface ChatSender {

    @RedisSender(channel = "chat-messages")
    void sendChatMessage(ChatMessagePacket packet);
}
```

Then, create a sender instance:

```java
ChatSender sender = redis.createSender(ChatSender.class);
```

You can then use the sender to publish messages:

```java
sender.sendChatMessage(new ChatMessagePacket("user1", "Hello, world!"));