This guide will show you how to correctly configure formatters for Bandyer SDK.

## Table of contents:

- [Overview](#overview)
- [NSFormatter](#nsformatter)
- [The Call title formatter](#the-call-title-formatter)
- [The Channel title formatter](#the-channel-title-formatter)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#whats-next)

## Overview

The formatter used inside Bandyer SDK is a subclass of [NSFormatter][nsformatter-doc-ref]. 

Through Bandyer SDK formattiong options, you can easly change visualization of user related information inside the 
[Call view controller][call-view-controller-doc-ref] and
[Channel view controller][channel-view-controller-doc-ref].

## NSFormatter

The required formatter acts like a traditional formatter, so to let it work you need to implement [stringForObjectValue][stringForObjectValue-doc-ref] method.

The next code snippet transforms [BDKUserInfoDisplayItem][user-info-display-item-doc-ref] object in a concatenation of first name and last name, joined by an asterisk (for example "John * Doe" will be displayed).

```objective-c
//Header

#import <Foundation/Foundation.h>

NS_ASSUME_NONNULL_BEGIN

@interface AsteriskFormatter : NSFormatter

@end

NS_ASSUME_NONNULL_END


```

```objective-c
//Implementation

#import <Bandyer/Bandyer.h>

#import "AsteriskFormatter.h"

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

To change visualization of user related properties inside `BDKCallViewController` you need to configure the [CallWindow][call-window-doc-ref], passing your custom formatter to the instance of [BDKCallViewControllerConfiguration][call-view-controller-configuration-doc-ref].

> By default, if no `callInfoTitleFormatter` is set, the Bandyer SDK will use a default one, the one concatenating first name and last name with an empty space (for example "John Doe" will be displayed).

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

To change visualization of user related properties inside `ChannelViewController` navigation title you need to configure the `ChannelViewController ` instance, passing your custom formatter to the instance of 
[ChannelViewControllerConfiguration][channel-view-controller-configuration-doc-ref].

> By default, if no `formatter ` is set, the Bandyer SDK will use a default one, the one concatenating first name and last name with an empty space (for example "John Doe" will be displayed).

```objective-c
//With this configuration, the Channel View controller will embed an audio and a video `UIBarButtonItem`.
//We are not passing an instance of `BDKUserInfoFetcher`, so the Bandyer SDK will use the global one if set 
//at initialization time, otherwise a default one.

BCHChannelViewControllerConfiguration* configuration = [[BCHChannelViewControllerConfiguration alloc] formatter:[AsteriskFormatter new]];
 
channelViewController.configuration = configuration;
```

```swift    
//With this configuration, the Channel View controller will embed an audio and a video `UIBarButtonItem`.
//We are not passing an instance of `BDKUserInfoFetcher`, so the Bandyer SDK will use the global one if set 
//at initialization time, otherwise a default one.

let config = ChannelViewControllerConfiguration(formnatter: AsteriskFormatter())

channelViewController.configuration = configuration
```

[nsformatter-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter
[call-view-controller-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKCallViewController.html
[channel-view-controller-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/ChannelViewController.html
[stringForObjectValue-doc-ref]: https://developer.apple.com/documentation/foundation/nsformatter/1415993-stringforobjectvalue 
[user-info-display-item-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKUserInfoDisplayItem.html
[call-window-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/CallWindow.html
[call-view-controller-configuration-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKCallViewControllerConfiguration.html
[channel-view-controller-configuration-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/ChannelViewControllerConfiguration.html