This guide will show you how to interact with the Channel view controller. If you are integrating a 2.x version of the SDK you should take a look at this [guide][open-chat-guide-2.x] instead.

## Table of contents:

- [Overview](#overview)
- [The OpenChat Intent](#the-openchat-intent)
- [The configuration](#the-configuration)
- [The ChannelViewController](#the-channelviewcontroller)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#whats-next)

## Overview

The [ChannelViewController][channel-viewcontroller-doc-ref] is the UI designed for you surrounding the chat services. Using this controller is real easy to send/receive messages. All the job is made for you, you have just to init the view controller and configure it, following these steps:

1. **Connect the SDK with the chat tool enabled.**
2. **Create an intent containing the information needed to open a chat** (Required)**.**
3. **Configure the navigation bar appearance** (Optional)**.**
4. **Provide the intent and the configuration to the view controller.**

From now on we are assuming you read the previous guides regarding the [chat client life cycle][chat-client-lifecycle-guide].

## The OpenChat Intent

In order to tell the SDK who you want to chat with you must create an [OpenChatIntent][open-chat-intent-doc-ref]. You must provide this object the user id for the user you want to chat with, or a chat notification object received when an in-app notification is tapped by the user.

<details>

<summary>Swift example</summary>

```swift
// This is the notification instance received by the SDK
let notification: ChatNotification 

//here we are creating a OpenChatIntent instance
let intent = OpenChatIntent.openChat(from: notification)
```

```swift
let userAlias = "" // This is the id of the user we want to chat with

// Here we are creating a OpenChatIntent instance
let intent = OpenChatIntent.openChat(with: userAlias)
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
// This is the notification instance received by the SDK
BDKChatNotification *notification; 

// Here we are creating a BDKOpenChatIntent instance
BDKOpenChatIntent *intent = [BDKOpenChatIntent openChatFrom:notification];
```

```objective-c
NSString *userAlias; // This is the id of the user we want to chat with

// Here we are creating a BDKOpenChatIntent instance
BDKOpenChatIntent *intent = [BDKOpenChatIntent openChatWith:userAlias];
```

</details>

The intent will carry all the necessary information for opening the chat UI. Once initialized, you have to pass it to a [ChannelViewController][channel-viewcontroller-doc-ref] instance through the `intent` property.

## The configuration

The [ChannelViewControllerConfiguration][channel-viewcontroller-configuration-doc-ref] class is the object responsible for holding the configuration options of the [ChannelViewController][channel-viewcontroller-doc-ref]. 

> By default, if the default initializer is used or no configuration object is provided to the [ChannelViewController][channel-viewcontroller-doc-ref], the video and audio call buttons are showed on the view controller's navigation bar.

<details>

<summary>Swift example</summary>

```swift
// Here we are configuring the channel view controller:
// if audioButton is true, the channel view controller will show audio button on nav bar;
// if videoButton is true, the channel view controller will show video button on nav bar;
        
let configuration = ChannelViewControllerConfiguration(audioButton: true, videoButton: true)
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
// Here we are configuring the channel view controller:
// if audioButton is true, the channel view controller will show audio button on nav bar;
// if videoButton is true, the channel view controller will show video button on nav bar;

BDKChannelViewControllerConfiguration* configuration = [[BDKChannelViewControllerConfiguration alloc] initWithAudioButton:YES videoButton:YES];
```

</details>

## The ChannelViewController

Once you have created an [OpenChatIntent][open-chat-intent-doc-ref] intent and a [ChannelViewControllerConfiguration][channel-viewcontroller-configuration-doc-ref] object, you can initialize a [ChannelViewController][channel-viewcontroller-doc-ref] instance and present it.

<details>

<summary>Swift example</summary>

```swift
class MyViewController: UIViewController {

    func openChat(with user: String) {
        let intent = OpenChatIntent.openChat(with: user)
        let configuration = ChannelViewControllerConfiguration(audioButton: true, videoButton: true)

        let channelViewController = ChannelViewController()
        channelViewController.configuration = configuration
        channelViewController.intent = intent
        channelViewController.delegate = self
    
        present(channelViewController, animated: true)
    }
}

// MARK: - Channel view controller delegate

extension MyViewController: ChannelViewControllerDelegate {

    func channelViewControllerDidFinish(_ controller: ChannelViewController) {
        // This delegate method is invoked when the Channel View Controller has finish his job.
        // Here you must dismiss BCHChannelViewController.
    }

    func channelViewController(_ controller: ChannelViewController, didTapAudioCallWith users: [String]) {
        // This delegate method is invoked when the user press on the audio call button on the NavigationBar.
        // Here you must present Call View controller.
    }

    func channelViewController(_ controller: ChannelViewController, didTapVideoCallWith users: [String]) {
        // This delegate method is invoked when the user press on the video call button on the NavigationBar.
        // Here you must present Call View controller.
    }
}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
@implementation MyViewController

- (void)openChatWithUser:(NSString *)user
{
    BDKOpenChatIntent *intent = [BDKOpenChatIntent openChatWith:user]
    BDKChannelViewControllerConfiguration* configuration = [[BDKChannelViewControllerConfiguration alloc] initWithAudioButton:YES videoButton:YES];

    BDKChannelViewController *channelViewController = [[BDKChannelViewController alloc] init];
    channelViewController.configuration = configuration;
    channelViewController.intent = intent;
    channelViewController.delegate = self;
    
    [self presentViewController:channelViewController animated:YES, completion:NULL];
}

#pragma mark - Channel view controller delegate

- (void)channelViewControllerDidFinish:(BDKChannelViewController *)controller
{
    // This delegate method is invoked when the Channel View Controller has finish his job.
    // Here you must dismiss BCHChannelViewController.
}

- (void)channelViewController:(BDKChannelViewController *)controller didTapAudioCallWith:(NSArray *)users
{
    // This delegate method is invoked when the user press on the audio call button on the NavigationBar.
    // Here you must present Call View controller.
}

- (void)channelViewController:(BDKChannelViewController *)controller didTapVideoCallWith:(NSArray *)users
{
    // This delegate method is invoked when the user press on the video call button on the NavigationBar.
    // Here you must present Call View controller.
}

@end
```

</details>

**That's it!** the steps you've seen are the only steps required to start sending/receiving messages.

## Where to go from here

The next guide [In-app notifications][in-app-notifications-guide] will teach you how to show an in-app notification every time a message is received. Also, if you haven't already, we suggest you to take a look at our sample apps ([objective-c][objc-samples], [swift][swift-samples]) to see how to start sending/receiving messages in a real app.

## What's next 

- [In-app notifications][in-app-notifications-guide]
- [Customizing user information][custom-user-info-guide]

[channel-viewcontroller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewController.html
[channel-viewcontroller-configuration-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewControllerConfiguration.html
[open-chat-intent-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/OpenChatIntent.html
[chat-client-lifecycle-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Chat-client-life-cycle-3.x
[in-app-notifications-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/In-app-notifications-3.x
[custom-user-info-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information-3.x
[objc-samples]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples-Objc
[swift-samples]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples
[open-chat-guide-2.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Opening-chat-2.x
 