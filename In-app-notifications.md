This guide is meant for Kaleyra Video 4.0 version. If you are using a 3.x version please take a look this [guide][in-app-notifications-guide-3.x] instead.

# Table of contents

- [Overview](#overview)
- [Start / Stop](#start--stop)
- [Chat notifications](#chat-notifications)
- [What's next](#whats-next) 

## Overview

The [InAppNotifications][in-app-notifications-doc-ref] component is responsible for managing when in-app notifications should be displayed, where they should appear on screen and respond to user interactions. It provides a convenient API you can use to be notified when a user interacts with one in-app notification. [InAppNotifications][in-app-notifications-doc-ref] clients are responsible for enabling or disabling in-app notifications, they are also responsible for updating the user interface of their app, navigating the user to the Kaleyra Video provided app screens when the user interacts with any notification. 
We will guide you through all the steps required to integrate Kaleyra Video in-app notifications in your app in a moment, but first let us point out what in-app notifications are not. In-app notifications are not a replacement for standard push notifications, nor they are related whatsoever.

## Start / Stop

In order to start showing in-app notifications to users, the [InAppNotifications][in-app-notifications-doc-ref] must be started. You can retrieve an [InAppNotifications][in-app-notifications-doc-ref] instance from the [Conversation][conversation-doc-ref] instance, then you can start it calling the `start` method. We strongly suggest you to do it in one of your main view controllers after the user as signed-in.

The following snippets of code will show you how to start the notifications coordinator:

```swift
class MyViewController: UIViewController {

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        KaleyraVideo.instance.conversation?.notifications.delegate = self
        KaleyraVideo.instance.conversation?.notifications.start()
    }
}
```

As you might have noticed we also registered the view controller as an [InAppNotificationsDelegate][in-app-notifications-delegate-doc-ref]. Conforming as delegate is mandatory if you want to react to in-app notifications being touched by your users.
Once started, in-app notifications are enabled so when a new chat message is received your user will be presented an in-app notification when your user is not facing the chat screen.
Don't forget to stop the [InAppNotifications][in-app-notifications-doc-ref] when you don't wont your user to be bothered with in-app notifications or when your user signs off. To do that the [InAppNotifications][in-app-notifications-doc-ref] provides a `stop` method. The following snippets of code will stop the coordinator when the view controller is dismissed pretending the used signed off.

```swift
class MyViewController: UIViewController {

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        
        KaleyraVideo.instance.conversation?.notifications.stop()
    }
}
```

## Chat notifications

In-app chat notifications are presented to your user when she/he is not facing the [ChatViewController][chat-controller-doc-ref] for the chat channel where the message belongs to. Whenever your user touches the notification, the [InAppNotificationsDelegate][in-app-notifications-delegate-doc-ref] `onTouch(_ notification: ChatNotification)` method is called. You are responsible for handling that interaction presenting a [ChatViewController][chat-controller-doc-ref], if you are not acquainted with this topic please head over to our [Opening a chat guide][open-chat-guide].

The following snippets of code will show you how to respond to a chat notification being touched by a user:

```swift
extension MyViewController: InAppNotificationsDelegate {

    func onTouch(_ notification: ChatNotification) {
        if presentedViewController is ChatViewController {
            presentedViewController?.dismiss(animated: true) { [weak self] in
                self?.presentChat(from: notification)
            }
        } else {
            presentChat(from: notification)
        }
    }
    
    private func presentChat(from notification: ChatNotification) {
        let controller = ChatViewController(intent: .chat(id: notification.chatId), configuration: .init())
        controller.delegate = self
        present(controller, animated: true)
    }
}
```

## What's next

- [Customizing the user information][customizing-user-info-guide]

[in-app-notifications-guide-3.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications-3.x
[in-app-notifications-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotifications
[in-app-notifications-delegate-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotificationsdelegate
[chat-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/chatviewcontroller
[conversation-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conversation
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat
[customizing-user-info-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information