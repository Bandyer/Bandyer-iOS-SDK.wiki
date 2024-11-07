# Table of contents:

- [Overview](#overview)
- [NSFormatter](#nsformatter)
- [The Call title formatter](#the-call-title-formatter)
- [The Channel title formatter](#the-channel-title-formatter)
- [In-app notifications coordinator formatter](#in--app-notifications-coordinator-formatter)

> [!WARNING]
> Formatters have been deprecated since 4.0 version. You should follow this guide only if you are integrating an older version of the SDK.

## Overview

The Kaleyra Video provides a set of UI screens ready to be used out of the box saving you from the hassle of making and mantaining complex UI screens that don't belong to your app domain. Examples of these UI screens are the [ChannelViewController][channel-view-controller-doc-ref] or the [CallViewController][call-view-controller-doc-ref]. However, at the moment, those UI screens are not a lot customizable, you cannot change the layout of the call UI for example. One point of customization, though, is represented by formatters. [ChannelViewController][channel-view-controller-doc-ref], [CallViewController][call-view-controller-doc-ref] and in-app notifications can be customized a little bit when they present user related information. 

![Call UI with formatted title](img/3/userdetails/custom-user-info-2.png)

If you take a look a the image above, you'll notice at the top of the screen the callee full name is shown. As you might recall from the [customizing user information guide][customizing-user-information-guide] the BandyerSDK does know nothing about user information, so how is it possible the callee fullname is presented on the top of that screen? It happens that the Kaleyra Video SDK uses two customizable components, one for retrieving user information, the [UserDetailsProvider][user-details-provider-doc-ref] (if you want to know how it works, you should head over to the [Fetching user information][customizing-user-information-guide-fetching-info-section] section in the [customizing user information guide][customizing-user-information-guide]), one for "formatting" the user information retrieved using the [UserDetailsProvider][user-details-provider-doc-ref], namely a [formatter][nsformatter-doc-ref]. 
The Kaleyra Video SDK allows you to change how user information are presented in three major places: the callee information in the call UI, the navigation bar item in the chat UI, and the in-app notification title. You can make those changes providing a custom [NSFormatter][nsformatter-doc-ref] subclass when you are about to present the [CallViewController][call-view-controller-doc-ref] or the [ChannelViewController][channel-view-controller-doc-ref]. You can also provide your custom formatter to the [In-app notifications coordinator][in-app-notifications-coordinator-doc-ref].

## NSFormatter

Your custom formatter is just an [NSFormatter][nsformatter-doc-ref] subclass, some data comes in (will get to that in a moment), a string comes out. The Kaleyra Video SDK will call the [NSFormatter][nsformatter-doc-ref] [stringForObjectValue][stringForObjectValue-doc-ref] method providing a [UserDetails][user-details-doc-ref] or an array filled with [UserDetails][user-details-doc-ref] items as first argument. It is up to you to decide what the returned string should or should not contain.

The following snippet of code will show you how to use a custom formatter that concatenate the user's first and last name joined by an asterisk (for example, given the user is named "John Doe" the returned string will look like "John * Doe").

<details>

<summary>Swift example</summary>

```swift
import Bandyer

class AsteriskFormatter: Formatter {

    override func string(for obj: Any?) -> String? {
        guard let items = obj as? [UserDetails], let item = items.first else {
            return nil
        }

        return (item.firstname ?? "") + " * " + (item.lastname ?? "")
    }
}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c

#import <Foundation/Foundation.h>
#import <Bandyer/Bandyer.h>

@interface AsteriskFormatter : NSFormatter

@end

@implementation AsteriskFormatter

- (NSString *)stringForObjectValue:(id)obj {
    
    NSArray<BDKUserDetails*>* items = (NSArray<BDKUserDetails*> *) obj;
    
    if (items != nil) 
    {
        BDKUserDetails * item = items.firstObject;
        if (item) 
        {
            NSString* firstName = item.firstname ? item.firstname : @"";
            NSString* lastName = item.lastname ? item.lastname : @"";
            return [NSString stringWithFormat:@"%@ * %@", firstName, lastName];
        }
    }
    
    return nil;
}

@end

```

</details>

## The Call title formatter

To change visualization of user related properties inside a `CallViewController` you need to configure the [CallWindow][call-window-doc-ref] passing your custom formatter to the builder of the [CallViewControllerConfiguration][call-view-controller-configuration-doc-ref].

> [!NOTE]
> By default, if no `callInfoTitleFormatter` is set, the Kaleyra Video SDK will use a default one, concatenating the user's first and last name with an empty space (for example "John Doe" will be displayed).

<details>

<summary>Swift example</summary>

```swift    
let config = CallViewControllerConfigurationBuilder()
                 .withCallInfoTitleFormatter(AsteriskFormatter())
                 .build()

callWindow.setConfiguration(config)
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
BDKCallViewControllerConfiguration *config = BDKCallViewControllerConfigurationBuilder
                                                                              .create()
                                                                              .withCallInfoTitleFormatter([AsteriskFormatter new])
                                                                              .build();
          
[self.callWindow setConfiguration:config];
```

</details>

## The Channel title formatter

To change visualization of user related properties inside `ChannelViewController` navigation title you need to configure the `ChannelViewController ` instance, passing your custom formatter to the instance of [ChannelViewControllerConfiguration][channel-view-controller-configuration-doc-ref].

> [!NOTE]
> By default, if no `formatter ` is set, the Kaleyra Video SDK will use a default one, concatenating the user's first and last name with an empty space (for example "John Doe" will be displayed).

<details>

<summary>Swift example</summary>

```swift    
let config = ChannelViewControllerConfiguration(formatter: AsteriskFormatter())
channelViewController.configuration = configuration
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
BDKChannelViewControllerConfiguration* configuration = [[BDKChannelViewControllerConfiguration alloc] formatter:[AsteriskFormatter new]]; 
channelViewController.configuration = configuration;
```

</details>

## In-app notifications coordinator formatter

Likewise the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] has a formatter property where you can set your custom formatter. As always, if you don't provide a custom formatter, a default one will be used instead.
The following snippets of code will show how to setup the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] formatter with the `AsteriskFormatter` used throughout this guide. 

<details>

<summary>Swift example</summary>

```swift
let formatter = AsteriskFormatter()
BandyerSDK.instance.notificationsCoordinator?.formatter = formatter
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
NSFormatter *formatter = [AsteriskFormatter new];
BandyerSDK.instance.notificationsCoordinator.formatter = formatter;
```

</details>

[nsformatter-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter
[call-view-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BDKCallViewController.html
[channel-view-controller-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewController.html
[stringForObjectValue-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter/1415993-stringforobjectvalue 
[user-details-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/UserDetails.html
[call-window-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/CallWindow.html
[call-view-controller-configuration-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BDKCallViewControllerConfiguration.html
[channel-view-controller-configuration-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewControllerConfiguration.html
[customizing-user-information-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information-3.x
[customizing-user-information-guide-fetching-info-section]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information-3.x#fetching-user-information
[user-details-provider-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/UserDetailsProvider.html
[in-app-notifications-coordinator-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/BDKInAppNotificationsCoordinator.html