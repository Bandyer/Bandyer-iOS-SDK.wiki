## Table of contents:

- [Overview](#overview)
- [NSFormatter](#nsformatter)
- [The Call title formatter](#the-call-title-formatter)
- [The Channel title formatter](#the-channel-title-formatter)
- [In-app notifications coordinator formatter](#in--app-notifications-coordinator-formatter)

## Overview

The BandyerSDK provides a set of UI screens ready to be used out of the box saving you from the hassle of making and mantaining complex UI screens that don't belong to your app domain. Examples of these UI screens are the [ChannelViewController][channel-view-controller-doc-ref] or the [CallViewController][call-view-controller-doc-ref]. However, at the moment, those UI screens are not a lot customizable, you cannot change the layout of the call UI for example. One point of customization, though, is represented by formatters. [ChannelViewController][channel-view-controller-doc-ref], [CallViewController][call-view-controller-doc-ref] and in-app notifications can be customized a little bit when they present user related information. 

![Call UI with formatted title](img/custom-formatter-call-ui-title.png)

If you take a look a the image above, you'll notice at the top of the screen the callee full name is shown. As you might recall from the [customizing user information guide][customizing-user-information-guide] the BandyerSDK does know nothing about user information, so how is it possible the callee fullname is presented on the top of that screen? It happens that the BandyerSDK uses two customizable components, one for retrieving user information, the [BDKUserInfoFetcher][user-info-fetcher-doc-ref] (if you want to know how it works, you should head over to the [Fetching user information][customizing-user-information-guide-fetching-info-section] section in the [customizing user information guide][customizing-user-information-guide]), one for "formatting" the user information retrieved using the [BDKUserInfoFetcher][user-info-fetcher-doc-ref], namely a [formatter][nsformatter-doc-ref]. 
The BandyerSDK allows you to change how user information are presented in three major places: the callee information in the call UI, the navigation bar item in the chat UI, and the in-app notification title. You can make those changes providing a custom [NSFormatter][nsformatter-doc-ref] subclass when you are about to present the [CallViewController][call-view-controller-doc-ref] or the [ChannelViewController][channel-view-controller-doc-ref]. You can also provide your custom formatter to the [In-app notifications coordinator][in-app-notifications-coordinator-doc-ref].

## NSFormatter

Your custom formatter is just an [NSFormatter][nsformatter-doc-ref] subclass, some data comes in (will get to that in a moment), a string comes out. The BandyerSDK will call the [NSFormatter][nsformatter-doc-ref] [stringForObjectValue][stringForObjectValue-doc-ref] method providing a [BDKUserInfoDisplayItem][user-display-item-doc-ref] or an array filled with [BDKUserInfoDisplayItem][user-display-item-doc-ref] items as first argument. It is up to you to decide what the returned string should or should not contain.

The following snippet of code will show you how to use a custom formatter that concatenate the user's first and last name joined by an asterisk (for example, given the user is named "John Doe" the returned string will look like "John * Doe").

```objective-c

#import <Foundation/Foundation.h>
#import <Bandyer/Bandyer.h>

@interface AsteriskFormatter : NSFormatter

@end

@implementation AsteriskFormatter

- (NSString *)stringForObjectValue:(id)obj {
    
    NSArray<BDKUserInfoDisplayItem*>* items = (NSArray<BDKUserInfoDisplayItem*> *) obj;
    
    if (items) {
        BDKUserInfoDisplayItem * item = items.firstObject;
        if (item) {
            NSString* firstName = item.firstName ? item.firstName : @"";
            NSString* lastName = item.lastName ? item.lastName : @"";
            return [NSString stringWithFormat:@"%@ * %@", firstName, lastName];
        }
    }
    
    return nil;
}

@end

```

```swift
import Bandyer

class AsteriskFormatter: Formatter {

    override func string(for obj: Any?) -> String? {
        guard let items = obj as? [BDKUserInfoDisplayItem], let item = items.first else {
            return nil
        }

        return (item.firstName ?? "") + " * " + (item.lastName ?? "")
    }
}
```

## The Call title formatter

To change visualization of user related properties inside a `BDKCallViewController` you need to configure the [CallWindow][call-window-doc-ref] passing your custom formatter to the instance of [BDKCallViewControllerConfiguration][call-view-controller-configuration-doc-ref].

> By default, if no `callInfoTitleFormatter` is set, the Bandyer SDK will use a default one, concatenating the user's first and last name with an empty space (for example "John Doe" will be displayed).

```objective-c
 BDKCallViewControllerConfiguration *config = [BDKCallViewControllerConfiguration new];
 
 config.callInfoTitleFormatter = [[AsteriskFormatter alloc] init];
          
 [self.callWindow setConfiguration:config];
```

```swift    
let config = CallViewControllerConfiguration()

config.callInfoTitleFormatter = AsteriskFormatter()

callWindow.setConfiguration(config)
```

## The Channel title formatter

To change visualization of user related properties inside `ChannelViewController` navigation title you need to configure the `ChannelViewController ` instance, passing your custom formatter to the instance of [ChannelViewControllerConfiguration][channel-view-controller-configuration-doc-ref].

> By default, if no `formatter ` is set, the Bandyer SDK will use a default one, concatenating the user's first and last name with an empty space (for example "John Doe" will be displayed).

```objective-c
BCHChannelViewControllerConfiguration* configuration = [[BCHChannelViewControllerConfiguration alloc] formatter:[AsteriskFormatter new]]; 
channelViewController.configuration = configuration;
```

```swift    
let config = ChannelViewControllerConfiguration(formnatter: AsteriskFormatter())
channelViewController.configuration = configuration
```

## In-app notifications coordinator formatter

Likewise the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] has a formatter property where you can set your custom formatter. As always, if you don't provide a custom formatter, a default one will be used instead.
The following snippets of code will show how to setup the [InAppNotificationsCoordinator][in-app-notifications-coordinator-doc-ref] formatter with the `AsteriskFormatter` used throughout this guide. 

```swift
let formatter = AsteriskFormatter()
BandyerSDK.instance().notificationsCoordinator?.formatter = formatter
```

```objective-c
NSFormatter *formatter = [AsteriskFormatter new];
BandyerSDK.instance.notificationsCoordinator.formatter = formatter;
```

[nsformatter-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter
[call-view-controller-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewController.html
[channel-view-controller-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewController.html
[stringForObjectValue-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter/1415993-stringforobjectvalue 
[user-info-display-item-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKUserInfoDisplayItem.html
[call-window-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/CallWindow.html
[call-view-controller-configuration-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewControllerConfiguration.html
[channel-view-controller-configuration-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewControllerConfiguration.html
[customizing-user-information-guide]: https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Customizing-user-information
[customizing-user-information-guide-fetching-info-section]: https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Customizing-user-information#fetching-user-information
[user-info-fetcher-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Protocols/BDKUserInfoFetcher.html
[in-app-notifications-coordinator-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Protocols/BDKInAppNotificationsCoordinator.html
[user-display-item-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKUserInfoDisplayItem.html