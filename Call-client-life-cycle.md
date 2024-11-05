The following guide will teach you how to handle the call client lifecycle for the 4.0 version, if you are looking for the 3.x version take a look a this [guide][call-client-lifecycle-guide-3.x] instead.

# Conference

The Kaleyra Video SDK conference is the component managing the call capabilities of the SDK.

## Table of contents

- [Lifecycle](#lifecyle)
- [State changes](#state-changes)
- [Calls](#calls)
- [What's next](#whats-next)

## Lifecycle

The lifecycle of the Kaleyra Video [conference][conference-doc-ref] begins after the configuration of the SDK. Once the SDK is configured, a conference object will be created and it will be accessible from the KaleyraVideo singleton instance. When the SDK is told to start connecting, it will try to connect to the KaleyraVideo platform and the conference object state will change reflecting the state of the connection with its services. While in the **connected** state, the SDK can place outgoing calls, receive incoming calls, and it can handle the state of any ongoing call. Whereas, while in any other state, it can't do such things, so outgoing calls cannot be started, incoming calls won't be received, and so on.
When your app goes in background, the call client is paused automatically, closing any connection to the Kaleyra Video platform (unless there's a call in progress), and it resumes automatically when your app returns in foreground. As you might expect, while in those states the SDK cannot perform any task, nor it can receive incoming calls (unless you have integrated [VoIP notifications][voip-notifications-guide] in your app). 

## State changes

In order to be notified about conference connection state changes, you can and you should subscribe as a subscriber to the conference **statePublisher**.
The following code listing will show you how to subscribe as subscriber of the [conference][conference-doc-ref] state publisher:

```swift
KaleyraVideo.instance.conference?.statePublisher.removeDuplicates().receive(on: DispatchQueue.main).sink { state in
    debugPrint("Conference state changed \(state)")
}.store(in: &subscriptions)
```
> [!NOTE]
> Subscribers will be notified on a background queue unless you subscribe to a different scheduler

## Calls

You can and you should also subscribe to the **callPublisher** property of the [conference][conference-doc-ref] object to get notified when an incoming call is received via WebSocket or VoIP notifications, or when an outgoing call is ready to be presented to the end user.

```swift
KaleyraVideo.instance.conference?.callPublisher.compactMap({ $0 }).receive(on: DispatchQueue.main).sink { call in
    // Show the call user interface
}.store(in: &subscriptions)
```
> [!NOTE]
> Subscribers will be notified on a background queue unless you subscribe to a different scheduler

## What's next

- [Making an outgoing call][outgoing-call-guide]
- [Receiving an incoming call][incoming-call-guide]

[conference-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conference
[voip-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/VOIP-notifications
[outgoing-call-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Making-an-outgoing-call
[incoming-call-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Receiving-an-incoming-call
[call-client-lifecycle-guide-3.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Call-client-life-cycle-3.x
