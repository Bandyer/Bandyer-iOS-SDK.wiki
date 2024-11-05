This guide will show you how to make an outgoing call and how to present the call UI using the Kaleyra Video iOS SDK 4.x version. If you are looking for the 3.x version guide take a look [here][making-an-outgoing-call-guide-3.x].

# Table of contents:
- [Overview](#overview)
- [Connect the SDK](#connect-the-sdk)
- [Create an outgoing call](#create-an-outgoing-call)
    - [Options](#options)
- [Present the call user interface](#present-the-call-user-interface)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#whats-next)

# Overview

Making an outgoing call with the Kaleyra Video iOS SDK it's a simple and straightforward process. It requires you to do make few simple steps in your code to setup the call and the SDK will take care of the rest.
From now on we are assuming you read the previous guides regarding the [conference object and its lifecycle][call-client-lifecycle-guide].

The steps required to place an outgoing call are the following: 

1. **Connect the sdk**
1. **Create an outgoing call**
1. **Present the call user interface**

## Connect the SDK

Assuming the SDK is properly configured, you are required to connect it in order to start an outgoing call.

```swift
import UIKit
import KaleyraVideoSDK

@UIApplicationMain
final class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        var config = Config(appID: "My app id", region: .europe, environment: .sandbox)
        config.callKit = .enabled(.init(icon: UIImage(named: "callkit-icon")))
        config.voip = .automatic(listenForNotificationsInForeground: false)

        do {
            try KaleyraVideo.instance.configure(config)
            try KaleyraVideo.instance.connect(userId: "USER ALIAS", provider: RestAccessTokenProvider())
        } catch {
            print("Could not configure the SDK because of \(error)")
        }
        
        return true
    }
}
```

## Create an outgoing call

In order to tell the SDK who you want to create a call you must get the **conference** object from the singleton instance, then you can create the call:

```swift
KaleyraVideo.instance.conference?.call(callees: ["alice", "bob"], options: .init(type: .audioVideo), chatId: nil) { result in 
    do {
        try result.get()
        debugPrint("Call created successfully")
    } catch {
        debugPrint("An error occurred while creating the call \(error)")
    }
}
```

The conference [call method][call-method] takes several parameters:

- An array containing the id of the users you want to create a call with
- The options of the call
- The id of the chat associated with the call being created (if you don't provide an id a new chat will be created)

### Options

The [CallOptions][call-options-doc-ref] as the name implies contains the creation options for the call. Here's the options you can provide:

- Call type
- Recording type
- Maximum duration of the call

Here's an example showing you how to create an audio upgradable call with automatic recording and a maximum duration of 5 minutes:

```swift
KaleyraVideo.instance.conference?.call(callees: ["alice", "bob"], options: .init(type: .audioVideo, recording: .automatic, maxDuration: 300), chatId: nil) { result in 
    do {
        try result.get()
        debugPrint("Call created successfully")
    } catch {
        debugPrint("An error occurred while creating the call \(error)")
    }
}
```

#### Call types

There are three [call types][call-type-doc-ref] supported:

- Audio / Video
- Audio Upgradable
- Audio Only
 
The [audioVideo][audio-video-call-type-doc-ref] call type, as the name suggests, will make the Kaleyra Video iOS SDK start a video call. The [audioOnly][audio-only-call-type-doc-ref] call type will make the Kaleyra Video iOS SDK start a voice call which cannot be updated to a video call. The [audioUpgradable][audio-upgradable-call-type-doc-ref] call type, is a special call type which will start as a voice call and can be upgraded to a video call at any time by one of the call participants.

#### Recording type

You can provide three possible [values][recording-type-doc-ref]:

- Automatic, the call will be recorded from start to end.
- Manual, the call will be recorded when the administrator of the call starts the recording until the administrator interrupts the recording.
- None (nil), the call won't be recorded

#### Max duration

The maximum duration expressed in seconds after which the call will end. If you don't provide a duration, the call will end when all participants have left like a normal phone call.

## Present the call user interface

The last step needed in order to show the call to the user is to present the call user interface. Let's pretend you have a view controller from which you want to present the call user interface; once the **callPublisher** emits a call object you can present the [CallViewController][call-view-controller] associated with it:

```swift
import UIKit
import KaleyraVideoSDK

class MyViewController: UIViewController {

    lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)

    override func viewDidLoad() {
        super.viewDidLoad()

        KaleyraVideo.instance.conference?.callPublisher.compactMap({ $0 }).receive(on: DispatchQueue.main).sink { [weak self] call in
            self?.presentCall(call)
        }.store(in: &subscriptions)
    }
    
    private func present(call: Call) {
        let controller = CallViewController(call: call, configuration: .init())
        controller.delegate = self
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}

extension MyViewController: CallViewControllerDelegate {

    func callViewControllerDidFinish(_ controller: CallViewController) {
        callWindow.set(rootViewController: nil, animated: true) { _ in
            self.callWindow.isHidden = true
        }
    }
}
```

**That's it!** the steps you've seen are the only steps required to make an outgoing call.

## Where to go from here

The next guide [Receiving an incoming call][incoming-call-guide] will show you how to receive an incoming call. Also, if you haven't already, we suggest you to take a look at our [sample app][swift-sample-apps] to see how to make an outgoing call in a real app.

## What's next 

- [Receiving an incoming call][incoming-call-guide]
- [Customizing user information][customizing-user-information-guide]

[making-an-outgoing-call-guide-3.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Making-an-outgoing-call-3.x
[call-method]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conference/call(callees:options:chatId:completion:)
[call-client-lifecycle-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Call-client-life-cycle
[call-type-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions/calltype
[audio-video-call-type-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions/calltype/audiovideo
[audio-upgradable-call-type-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions/calltype/audioupgradable
[audio-only-call-type-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions/calltype/audioonly
[call-options-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions
[recording-type-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/calloptions/recordingtype
[call-view-controller]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/callviewcontroller
[incoming-call-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Receiving-an-incoming-call
[customizing-user-information-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information
[swift-sample-apps]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples