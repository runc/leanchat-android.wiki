收到消息的时候，应该把事件下发给相应的界面，如果正在跟这个人聊天，那么刷新界面。如果没有，看看是否需要消息提醒，如果需要，则在通知栏里通知一下。

如何做到呢？采用Listener监听器的方法。进入一个聊天界面的时候，到AVMessageReceiver中注册一个监听器，退出聊天界面的时候，移除一个监听器。

让ChatActivity 实现Listener接口onMessageUpdate，在这之中，判断一下是否到来的消息来自正在聊天的对方，若是的话，刷新页面，重新从数据库取出消息。

而在AVMessageReceiver中，维护一个监听器的集合，为什么要有多个监听器呢？因为消息更新的时候，要在最近会话列表页面和聊天界面同时更新。

同时我们要求onMessageUpdate返回一个boolean值，表明是否处理完毕，如果完毕了则不再继续把消息更新事件发送至下一个Listener。为什么这样子做呢？因为对方来了一条消息，正在和对方聊天的话，则将页面刷新，没有和对方聊天的话，则在通知栏通知一下。那么在一个一个Listener处理的同时，我们就要知道是否有Listener处理了这个到来的消息。通过返回boolean值来判断是否处理完毕。

```java
public interface MsgListener {
  public boolean onMessageUpdate(String otherId);// true的话 不再传递给下一个Listener
}
```

```java
  public static Set<MsgListener> msgListeners = new HashSet<MsgListener>();

  public static void addMsgListener(MsgListener listener) {
    msgListeners.add(listener);
  }

  public static void removeMsgListener(MsgListener listener) {
    msgListeners.remove(listener);
  }

```

在AVMessageReceiver的onMessage中，

```java
          boolean done=false;
          for(MsgListener listener:listeners){
            if(listener.onMessageUpdate(otherId)){
              done=true;
              break;
            }
          }
          if(!done){
              notifyMsg(context, msg, group);
          }
```

在ChatActivity中，
```java
@Override
  public boolean onMessageUpdate(String otherId) {
    if(otherId.equals(currentChatId())){
      loadNewMsg(false);
      return true;
    }
    return false;
  }
```

otherId是当前聊天的对象，如果是单聊，则为对方的peerId，如果是群聊，则为当前的groupId。那么在ChatActivity中，看看是否当前正在和otherId这个对象聊天，如果是的话，刷新页面。

没有任何监听器返回true的话，即表明没有和otherId这个对象聊天，则notify一下。