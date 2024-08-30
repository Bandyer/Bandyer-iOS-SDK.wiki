Starting from 1.5.0 version the BandyerSDK offers a component, namely [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref], handling the lifecycle of in-app notifications. 
If you are using an earlier BandyerSDK version you should take a look at the [In-app message notifications guide][in-app-message-notifications-guide] instead.

## Table of contents

- [Overview](#overview)
- [Start / Stop](#start--stop)
- [Chat notifications](#chat-notifications)
- [File sharing notifications](#file-sharing-notifications)
- [What's next](#whats-next) 

## Overview

The [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] component is responsible for managing when in-app notifications should be displayed, where the should appear on screen and respond to user interaction. It provides a convenient API you can use to be notified when a user interacts with one in-app notification. [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] clients are responsible for enabling or disabling in-app notifications, they are also responsible for updating the user interface of their app, navigating the user to the Bandyer provided app screens when the user interacts with any in-app notification. 
We will guide you through all the steps required to integrate Bandyer in-app notifications in your app in a moment, but first let us point out what in-app notifications are not. In-app notifications are not a replacement for standard push notifications, nor they are related whatsoever.

The [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] replaces the [MessageNotificationController][message-notification-controller-doc-ref], if you are upgrading from 1.4.0 version or lower you should take a look at the migration guide showing you how to replace the old [MessageNotificationController][message-notification-controller-doc-ref] with the new [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref].

## Start / Stop

In order to start showing in-app notifications to users, the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] must be started. You can retrieve an [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] instance from the BandyerSDK singleton instance, then you can start it calling the `start` method. We strongly suggest you to do it in one of your main view controllers after the user as signed-in.

The following snippets of code will show you how to start the notifications coordinator:

```swift
class MyViewController: UIViewController {

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        BandyerSDK.instance().notificationsCoordinator?.chatListener = self
        BandyerSDK.instance().notificationsCoordinator?.fileShareListener = self
        BandyerSDK.instance().notificationsCoordinator?.start()
    }
}
```

```objective-c
@implementation MyViewController

- (void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];

    BandyerSDK.instance.notificationsCoordinator.chatListener = self;
    BandyerSDK.instance.notificationsCoordinator.fileShareListener = self;
    [BandyerSDK.instance.notificationsCoordinator start];
}

@end
```

As you might have noticed we also registered the view controller as an [InAppChatNotificationTouchListener][in-app-chat-notification-touch-listener-doc-ref] and as [InAppFileShareNotificationTouchListener][in-app-fileshare-notification-touch-listener-doc-ref]. Conforming to those protocols is mandatory if you want to react to in-app notifications being touched by your users.
Once started, in-app notifications are enabled so when a new chat message is received or a new file is ready to be downloaded your user will be presented an in-app notification when your user is not facing the chat or file sharing screen.
Don't forget to stop the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] when you don't wont your user to be bothered with in-app notifications or when your user signs off. To do that the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] provides a `stop` method. The following snippets of code will stop the coordinator when the view controller is dismissed pretending the used signed off.

```swift
class MyViewController: UIViewController {
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        
        BandyerSDK.instance().notificationsCoordinator?.stop()
    }
}
```

```objective-c
@implementation MyViewController

- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];

    [BandyerSDK.instance.notificationsCoordinator stop];
}

@end
```

## Chat notifications

In-app chat notifications are presented to your user when she/he is not facing the [ChannelViewController][channel-view-controller-doc-ref] for the chat channel where the message belongs to. Whenever your user touches the notification, the [InAppChatNotificationTouchListener][in-app-chat-notification-touch-listener-doc-ref] `onTouch(_ notification: ChatNotification)` method is called. You are responsible for handling that interaction presenting a [ChannelViewController][channel-view-controller-doc-ref], if you are not acquainted with this topic please head over to our [Opening a chat guide][open-chat-guide].

The following snippets of code will show you how to respond to a chat notification being touched by a user:

```swift
extension MyViewController: InAppChatNotificationTouchListener {
    func onTouch(_ notification: ChatNotification) {
        if presentedViewController is ChannelViewController {
            presentedViewController?.dismiss(animated: true) { [weak self] in
                self?.presentChat(from: notification)
            }
        } else {
            presentChat(from: notification)
        }
    }
    
    private func presentChat(from notification: ChatNotification) {
        guard let intent = OpenChatIntent.openChat(from: notification) else {
            return
        }

	    let channelViewController = ChannelViewController()
	    channelViewController.delegate = self
	    channelViewController.intent = intent
	    // Channel view controller configuration has been omitted to keep this snippet concise and simple. You are required to configure the controller properly before presenting it	    
        present(channelViewController, animated: true)
    }
}
```

```objective-c
@implementation MyViewController

- (void)didTouchChatNotification:(BDKChatNotification * _Nonnull)notification
{
    if ([self.presentedViewController isKindOfClass:BDKChannelViewController.class])
    {
        [self.presentedViewController dismissViewControllerAnimated:YES completion:^{
            [self presentChatFrom:notification];
        }];
        return;
    }

    [self presentChatFrom:notification];
}

- (void)presentChatFrom:(BDKChatNotification *)notification
{
    BCHOpenChatIntent *intent = [BCHOpenChatIntent openChatFrom:notification];
    BCHChannelViewController *channelViewController = [[BDKChannelViewController alloc] init];
    channelViewController.delegate = self;
    channelViewController.intent = intent;
    // Channel view controller configuration has been omitted to keep this snippet concise and simple. You are required to configure the controller properly before presenting it
    [self presentViewController:channelViewController animated:YES completion:nil];    
}

@end
```

## File sharing notifications

In-app file sharing notifications are presented to your user when she/he is not facing the file sharing screen (file sharing screen is presented from the [CallViewController][call-view-controller-doc-ref] when a call is being performed). Whenever your user touches the notification, the [InAppFileShareNotificationTouchListener][in-app-fileshare-notification-touch-listener-doc-ref] `onTouch(_ notification: FileShareNotification)` method is called.

The following snippets of code will show you how to respond to a file sharing notification being touched by a user:

```swift
extension MyViewController: InAppFileShareNotificationTouchListener {
    func onTouch(_ notification: FileShareNotification) {
		// Here we are assuming the CallWindow is referenced in MyViewController
        callWindow?.presentCallViewController(for: OpenDownloadsIntent())
    }
}
```

```objective-c
@implementation MyViewController

- (void)didTouchFileShareNotification:(BDKFileShareNotification *)notification
{
    if (_callWindow)
    {
		// Here we are assuming the CallWindow is referenced in MyViewController    
        [self.callWindow presentCallViewControllerFor:[BDKOpenDownloadsIntent new] completion:^(NSError *_Nullable error) {}];
    }
}

@end
```

## What's next

- [Customizing the user information][customizing-user-info-guide]

[in-app-message-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-message-notifications
[in-app-notifications-coordinator-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKInAppNotificationsCoordinator.html
[message-notification-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Classes/MessageNotificationController.html
[in-app-chat-notification-touch-listener-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKInAppChatNotificationTouchListener.html 
[in-app-fileshare-notification-touch-listener-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Protocols/BDKInAppFileShareNotificationTouchListener.html 
[channel-view-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Classes/ChannelViewController.html
[call-view-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.10.0/Classes/BDKCallViewController.html
[open-chat-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-Chat
[customizing-user-info-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information