The Kaleyra Video chat client is the component responsible for managing the connection with our chat service. If you are integrating a 2.x version of the SDK you should take a look a [this guide][chat-client-lifecycle-guide-2.x] instead.

## Table of contents

- [Life cycle](#lifecyle)
- [State changes](#state-changes)
- [What's next](#whats-next)

## Life cycle

The life cycle of the Kaleyra Video [chat client][chat-client-doc-ref] is very simple and inspired by the call client life cycle. It can be in several [states][chat-client-state-doc-ref], you can inspect in which one the client is at any moment in time querying its [state][chat-client-state-property-doc-ref] property. 
Beware, you must configure the SDK adding the Chat tool during configuration, otherwise the chat client won't be started by the SDK.
It begins its lifecycle in the **stopped** state, and while in this state chat services won't be available. Once started, the client will eventually transition to the **running** state. While in that state all chat services will be available to your user and she / he will be able to send and receive messages. 
When your app goes in background, the chat client is paused automatically, closing any connection to Bandyer platform, and it resumes automatically when your app returns in foreground. As you might expect, while in those states the chat client cannot perform any task, nor it can receive or send any message. The SDK will automatically resume the connection to the chat service when your app returns in foreground.

## State changes

In order to be notified about chat client state changes, you should subscribe as a chat client observer conforming to the [ChatClientObserver][chat-client-observer-doc-ref] protocol. Here's a snippet of code showing you how to do it:

<details>

<summary>Swift example</summary>

```swift
class MyViewController: UIViewController, ChatClientObserver {

    func subscribeAsChatClientObserver() {
        BandyerSDK.instance.chatClient.add(observer: self, queue: .main)
    }
}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
@interface MyViewController <BDKChatClientObserver>
@end

@implementation MyViewController

- (void)subscribeAsChatClientObserver
{
    [BandyerSDK.instance.chatClient addObserver:self queue:dispatch_get_main_queue()];
}

@end
```

</details>

The chat client will keep a weak reference to its observers, so if you keep a strong reference to the client you can safely subscribe as an observer and you won't get a retain cycle.
The chat client has two method overloads for adding an object as an observer, the first method is `addObserver:` (`add(observer:))` in swift) the second one is `addObserver:queue:` (`add(observer:queue:))` in swift) (the former is just a convenience method that will call the latter providing a `nil` queue reference), as stated in our code documentation if you provide a `nil` queue as the second argument of the `addObserver:queue:`, your observer will be called **synchronously** on a background private queue, whereas if you provide a queue as the second argument in the method call, the observer will be called **asynchronously** on the queue you provided. You must take that into account if you manipulate your UI from one of the observer protocol method.

## What's next

- [Opening a chat][open-chat-guide]
- [In-app notifications][in-app-notifications-guide]

[chat-client-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/ChatClient.html
[chat-client-state-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Enums/ChatClientState.html
[chat-client-state-property-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/ChatClient.html#/c:@M@Bandyer@objc(pl)BDKChatClient(py)state
[chat-client-observer-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/ChatClientObserver.html
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat-3.x
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications-3.x
[chat-client-lifecycle-guide-2.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Chat-client-life-cycle-2.x