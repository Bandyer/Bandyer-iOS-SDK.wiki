The BandyerSDK chat client is the component responsible for managing the connection with our chat service. It's the unique entry point for enabling/disabling the chat service and it has a life cycle easy to understand and manage.

## Table of contents

- [Life cycle](#lifecyle)
- [State changes](#state-changes)
- [Start / Stop](#start--stop)
- [What's next](#whats-next)

## Life cycle

The life cycle of the BandyerSDK [chat client][chat-client-doc-ref] is very simple and inspired by the call client life cycle. It has six [state][chat-client-state-doc-ref] that you can inspect with the help of [state][chat-client-state-property-doc-ref] property of the chat client. 

The initial state of the client is [stopped][chat-state-stopped-doc-ref], so it's impossible to take advantage of the chat service. Once started, the client changes its internal state to [running][chat-state-running-doc-ref], your app can receive incoming messages and send messages using our services. Between those two states there is a transition state, [starting][chat-state-starting-doc-ref]: that means that you asked the client to start. You don't have to manage by yourself the background scenario, because in this condition the client will go in the [paused state][chat-state-paused-doc-ref], so it's impossible to receive and sending messages. Once the app will go in foreground, the state will change to [resuming][chat-state-resuming-doc-ref] and again in running when the client is connected.

Errors could happen to everyone, so there is also a [failed state][chat-state-failed-doc-ref] meaning you should try to restart the client or manage the error in other way.

## State changes

In order to be notified about chat client state changes, you should subscribe as a call client observer conforming to the [BCHChatClientObserver][chat-client-observer-doc-ref] protocol. To subscribe as an observer, you chan use this code snippet:

```objective-c
@implementation MyViewController

- (void)subscribeAsChatClientObserver
{
    [BandyerSDK.instance.chatClient addObserver:self queue:dispatch_get_main_queue()];
}

@end
```
```swift
class MyViewController: UIViewController {

    func subscribeAsChatClientObserver() {
        BandyerSDK.instance().chatClient.add(observer: self, queue: .main)
    }
}
```

The chat client will keep a weak reference to its observers, so you don't have to worry about possible retain cycles. Just add the observer to the client and all is already done for you.

You can also subscribe as observer passing `nil` to the queue parameter, or equivalently: 

```objective-c
@implementation MyViewController

- (void)subscribeAsChatClientObserver
{
    [BandyerSDK.instance.chatClient addObserver:self];
}

@end
```
```swift
class MyViewController: UIViewController {

    func subscribeAsChatClientObserver() {
        BandyerSDK.instance().chatClient.add(observer: self)
    }
}
```

In this case your observer will be called **synchronously** on a background private queue, whereas if you provide a queue, the observer will be called **asynchronously** on the queue you provided. Please pay attention to the queue you provide, since if you will not pass any queue, your UI could be blocked.

## Start / Stop

Since the initial state of the client is stopped, you must start it by yourself.
The [chat client][chat-client-doc-ref] provides the `start:` method (`start(_)` in swift) that you must call after the BandyerSDK has been initialized, otherwise an exception will be thrown. This method has one parameter which represent the "user_alias" of the currently logged user in your app. Once the [chat client][chat-client-observer-doc-ref] notifies your observer that has started running you can perform any task, like opening a channel view controller.

Whenever you don't need anymore the chat services, you must stop the client, using the `stop` method, for example when you log out your user or your app is going to be terminated.

## What's next

- [Opening a chat][open-chat-guide]
- [In-app notifications][in-app-notifications-guide]

[chat-client-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Protocols/BCHChatClient.html
[chat-client-state-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html
[chat-client-state-property-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Protocols/BCHChatClient.html#/c:objc(pl)BCHChatClient(py)state
[chat-client-observer-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Protocols/BCHChatClientObserver.html
[chat-state-stopped-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStateStopped
[chat-state-running-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStateRunning
[chat-state-starting-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStateStarting
[chat-state-paused-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStatePaused)
[chat-state-resuming-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStateResuming
[chat-state-failed-doc-ref]: (https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Enums/BCHChatClientState.html#/c:@E@BCHChatClientState@BCHChatClientStateFailed
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications