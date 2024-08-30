The BandyerSDK chat client is the component responsible for managing the connection with our chat service. It's the unique entry point for enabling/disabling the chat service and it has a life cycle easy to understand and manage. If you are integrating a 1.x version of the SDK you should take a look a [this guide][chat-client-lifecycle-guide-1.x] instead.

## Table of contents

- [Life cycle](#lifecyle)
- [State changes](#state-changes)
- [Start / Stop](#start--stop)
- [What's next](#whats-next)

## Life cycle

The life cycle of the BandyerSDK [chat client][chat-client-doc-ref] is very simple and inspired by the call client life cycle. It can be in several [states][chat-client-state-doc-ref], you can inspect in which one the client is at any moment in time querying its [state][chat-client-state-property-doc-ref] property. 
It begins its lifecycle in the [stopped][chat-state-stopped-doc-ref] state, and while in this state chat services won't be available. Once started, the client will eventually transition to the [running][chat-state-running-doc-ref] state. While in that state all chat services will be available to your user and she / he will be able to send and receive messages. 
When your app goes in background, the chat client is paused automatically, closing any connection to Bandyer platform, and it resumes automatically when your app returns in foreground. As you might expect, while in those states the chat client cannot perform any task, nor it can receive or send any message. You don't have to explicitly [pause](chat-client-pause-doc-ref) or [resume](chat-client-resume-doc-ref) the chat client when your app goes in background or returns in the active state, we'll take care of it for you.

## State changes

In order to be notified about chat client state changes, you should subscribe as a chat client observer conforming to the [ChatClientObserver][chat-client-observer-doc-ref] protocol. Here's a snippet of code showing you how to do it:

```swift
class MyViewController: UIViewController, ChatClientObserver {

    func subscribeAsChatClientObserver() {
        BandyerSDK.instance().chatClient.add(observer: self, queue: .main)
    }
}
```

```objective-c
@implementation MyViewController

- (void)subscribeAsChatClientObserver
{
    [BandyerSDK.instance.chatClient addObserver:self queue:dispatch_get_main_queue()];
}

@end
```

The chat client will keep a weak reference to its observers, so if you keep a strong reference to the client you can safely subscribe as an observer and you won't get a retain cycle.
The chat client has two method overloads for adding an object as an observer, the first method is `addObserver:` (`add(observer:))` in swift) the second one is `addObserver:queue:` (`add(observer:queue:))` in swift) (the former is just a convenience method that will call the latter providing a `nil` queue reference), as stated in our code documentation if you provide a `nil` queue as the second argument of the `addObserver:queue:`, your observer will be called **synchronously** on a background private queue, whereas if you provide a queue as the second argument in the method call, the observer will be called **asynchronously** on the queue you provided. You must take that into account if you manipulate your UI from one of the observer protocol method.

## Start / Stop

Since the initial state of the client is stopped, you must start it by yourself.
The [chat client][chat-client-doc-ref] provides the `start()` [method](chat-client-start) that you must call after the BandyerSDK has been initialized and after a user session has been opened. Once the [chat client][chat-client-observer-doc-ref] notifies your observer that has started running you can perform any task, like opening a channel view controller.
Remember also to call the `stop()` [method](chat-client-stop) on the client when you log out your user or when your app is going to be terminated.

## What's next

- [Opening a chat][open-chat-guide]
- [In-app notifications][in-app-notifications-guide]

[chat-client-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html
[chat-client-state-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html
[chat-client-state-property-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html#/c:objc(pl)BDKChatClient(py)state
[chat-client-observer-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClientObserver.html
[chat-state-stopped-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStateStopped
[chat-state-running-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStateRunning
[chat-state-starting-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStateStarting
[chat-state-paused-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStatePaused)
[chat-state-resuming-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStateResuming
[chat-state-failed-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Enums/BDKChatClientState.html#/c:@E@BDKChatClientState@BDKChatClientStateFailed
[chat-client-pause-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html#/c:objc(pl)BDKChatClient(im)pause
[chat-client-resume-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html#/c:objc(pl)BDKChatClient(im)resume 
[chat-client-start]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html#/c:objc(pl)BDKChatClient(im)start
[chat-client-stop]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKChatClient.html#/c:objc(pl)BDKChatClient(im)stop
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications
[chat-client-lifecycle-guide-1.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Chat-client-life-cycle-1.x