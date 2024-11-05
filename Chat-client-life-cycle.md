The following guide will teach you how to handle the conversation lifecycle for the 4.0 version, if you are looking for the 3.x version take a look a this [guide][chat-client-lifecycle-guide-3.x] instead.

# Table of contents

- [Lifecycle](#lifecyle)
- [State changes](#state-changes)
- [What's next](#whats-next)

## Lifecycle

The lifecycle of the Kaleyra Video [conversation][conversation-doc-ref] begins after the configuration of the SDK. Once the SDK is configured, a conversation object will be created and it will be accessible from the KaleyraVideo singleton instance. When the SDK is told to start connecting, it will try to connect to the KaleyraVideo platform and the conversation object state will change reflecting the state of the connection with its services.

## State changes

In order to be notified about conversation connection state changes, you can and you should subscribe as a subscriber to the conversation statePublisher. The following code listing will show you how to subscribe as subscriber of the conversation state publisher:

```swift
KaleyraVideo.instance.conversation?.statePublisher.removeDuplicates().receive(on: DispatchQueue.main).sink { state in
    debugPrint("Conversation state changed \(state)")
}.store(in: &subscriptions)
```

> [!NOTE]
> Subscribers will be notified on a background queue unless you subscribe to a different scheduler

## What's next

- [Opening a chat][open-chat-guide]
- [In-app notifications][in-app-notifications-guide]

[conversation-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conversation
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications
[chat-client-lifecycle-guide-3.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Chat-client-life-cycle-3.x