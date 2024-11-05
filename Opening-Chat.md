This guide will show you how to interact with the ChatViewController. If you are integrating a 3.x version of the SDK you should take a look at this [guide][open-chat-guide-3.x] instead.

# Table of contents:

- [Overview](#overview)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#whats-next)

# Overview

The [ChatViewController][chat-controller-doc] is the UI component responsible for presenting the user interface of a chat. These are the steps you need to take in order to present it:

1. **Connect the SDK**
2. **Create an instance.**
4. **Present the user interface**

From now on we are assuming you read the previous guides regarding the [conference object][chat-client-lifecycle-guide].

## Connect the SDK

Assuming the SDK is properly configured, you are required to connect it in order to present the chat user interface.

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

## Creating a ChatViewController instance

In order to tell the SDK who you want to chat with, you must create a [ChatViewController][chat-controller-doc] instance. You must provide this object the user id for the user you want to chat with, or the id of a chat. You should also provide a [configuration][configuration-doc-ref] object if you want to customize which buttons should be presented in its navigation bar. 

```swift
let controller = ChatViewController(intent: .chat(participant: "alice"), configuration: .init(audioButton: true, videoButton: true))
```

## Presenting a ChatViewController

Once you have created a [ChannelViewController][channel-viewcontroller-doc-ref] instance you can present it modally and respond to its events subscribing as its delegate.

```swift
final class MyViewController: UIViewController {

    func openChat(with user: String) {
        let controller = ChatViewController(intent: .chat(participant: user), configuration: .init(audioButton: true, videoButton: true))
        controller.delegate = self
        self.controller.present(controller, animated: true)
    }
}

extension MyViewController: ChatViewControllerDelegate {

    func chatViewControllerDidFinish(_ controller: ChatViewController) {
        controller.dismiss(animated: true)
    }

    func chatViewControllerDidTapAudioCallButton(_ controller: ChatViewController) {
        print("Start a voice call with \(controller.participants)")
    }

    func chatViewControllerDidTapVideoCallButton(_ controller: ChatViewController) {
        print("Start a video call with \(controller.participants)")
    }
}
```

**That's it!** the steps you've seen are the only steps required to start sending/receiving messages.

## Where to go from here

The next guide [In-app notifications][in-app-notifications-guide] will teach you how to show an in-app notification every time a message is received. Also, if you haven't already, we suggest you to take a look at our [sample app][swift-samples] to see how to start sending/receiving messages in a real app.

## What's next 

- [In-app notifications][in-app-notifications-guide]
- [Customizing user information][custom-user-info-guide]

[chat-controller-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/chatviewcontroller
[configuration-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/chatviewcontroller/configuration-swift.struct
[chat-client-lifecycle-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Chat-client-life-cycle
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications
[custom-user-info-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information
[swift-samples]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples
[open-chat-guide-2.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-chat-2.x
 