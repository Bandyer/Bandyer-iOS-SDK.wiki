The Bandyer iOS SDK has built-in support for [CallKit][callkit-doc-ref] framework. The SDK leverages the power of [CallKit][callkit-doc-ref] framework allowing your app to seamlessly integrate with the iOS call system. The SDK will take care of interfacing with [CallKit][callkit-doc-ref] framework without you to know how it works or that it exists at all. Well, sort of... there are a few caveats that must be taken into account.

## Table of Contents:

- [Requirements](#requirements)
- [Application Setup](#application-setup)
 	- [App background modes](#app-background-modes)
	- [Linking CallKit](#linking-callkit)
    - [Disabling CallKit for China AppStore](#disabling-callkit-for-china-appstore)
    - [App review rejection](#app-review-rejection)
- [SDK Configuration](#sdk-configuration)
	- [Localized App Name](#localized-app-name)
	- [App Icon](#app-icon)
	- [Custom ringtone](#custom-ringtone)
	- [Contact Handles](#contact-handles)
	- [Video Button](#video-button)
- [Opt-out CallKit](#opt-out-callkit)
- [Sample apps](#sample-apps)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#what-s-next)

## Requirements

- [CallKit][callkit-doc-ref] framework has been introduced in iOS 10.0, so it can be used from iOS 10.0 onward. 
- Requires you to specify some background application modes in your app configuration.
- Applications downloaded from the Chinese AppStore **MUST** disable CallKit framework

## Application Setup

The following steps will guide you through the configuration of your app to enable CallKit support in the BandyerSDK.

### App background modes

In order for [CallKit][callkit-doc-ref] to work properly the app background modes must be updated to let the system know that your App supports VOIP communication. This trivial step must be done once and then you can almost forget about it, but it is extremely important otherwise [CallKit][callkit-doc-ref] is not going to work. 
The easiest way to enable background modes is adding those capabilities through Xcode. Otherwise you can add those capabilities in your App Info.plist file by yourself.
The required background modes needed to make [CallKit][callkit-doc-ref] work are: `audio` and `voip`. 
You can enable them in Xcode's Capabilities panel of your App. Make sure "Background modes" switch is on and both "Audio, AirPlay and Picture in Picture" and "Voice over IP" checkboxes are enabled.

![App Background Modes Xcode](img/callkit-background-modes.png)


### Linking CallKit

[CallKit][callkit-doc-ref] framework is not a required SDK dependency (it is a weak dependency), so your app must link CallKit if you want to enable the support for it. In order for the SDK to be aware of it, you must link your app against **CallKit.framework**. 
To do so, open up your App project in **Xcode** and select your App .xcodeproj file in the "Project Navigator" panel. 

![CallKit linking step 1](img/callkit-linking-1.png)

Then, under the "General" tab, move to "Linked frameworks and Libraries" and select the "plus" icon. In the dialog panel that has open up, select **CallKit.framework** and click on the "Add" button.

![CallKit linking step 2](img/callkit-linking-2.png)

Now **CallKit.framework** should be listed in the "Linked Frameworks and Libraries" list.

![CallKit linking step 3](img/callkit-linking-3.png)

### Disabling CallKit for China AppStore

If you plan to release your app in the Chinese AppStore, please follow along this chapter. If you know you are not going to ship your application on the Chinese AppStore you can safely skip this chapter altogether.

Starting from May 2018, any app using the CallKit framework cannot be sold on the Chinese AppStore anymore. Chinese government has explicitly forbidden Apple from selling apps using CallKit on the Chinese AppStore. If you plan to release your app in the Chinese AppStore you **must** disable the BandyerSDK CallKit functionality before submitting your app for review. Even if you disable the CallKit functionality in your app, you **must** prove to app reviewers your app does not uses CallKit when it is downloaded from the Chinese AppStore (CallKit framework is linked to your app binary anyway because of BandyerSDK). 

In order to pass the app review process and comply with the Chinese laws, you have three options: 

#### Disable CallKit only for users having the Chinese region locale

This is the most preferred way to disable the CallKit framework only for Chinese audience. It can be easily accomplished by checking the device locale when setting up the BandyerSDK and disabling the SDK CallKit functionality when the locale country region is China. The following snippets of code show you how to do it:

```swift
import UIKit
import Bandyer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        let config = BDKConfig()

        if let regionCode = Locale.current.regionCode, regionCode.lowercased() == "cn" {
            config.isCallKitEnabled = false
        } else {
            config.isCallKitEnabled = true
        }

        BandyerSDK.instance().initialize(withApplicationId: "mAppId_31f6da9f24c1c7s01bd2c66a", config: config)

        return true
    }
}
```
```objective-c
#import "AppDelegate.h"
#import <Bandyer/Bandyer.h>

@interface AppDelegate ()

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKConfig *config = [BDKConfig new];
    if ([[NSLocale.currentLocale.countryCode lowercaseString] isEqualToString:@"cn"])
    {
        config.callKitEnabled = NO;
    } else
    {
        config.callKitEnabled = YES;
    }

    [BandyerSDK.instance initializeWithApplicationId:@"APP ID HERE" config:config];

    return YES;
}

@end

```

This solution has some drawbacks. First, let's pretend a Chinese user living in UK is using your app, if the user has set her/his device country region setting to "China mainland", CallKit functionality is going to be disabled for the user even if she/he should not be affected by the restriction enforced in China country. Second, you are going to face an App review rejection anyway, unless you inform the App reviewers telling them how your app disables CallKit when it is running on devices in China.

#### Make a specific app for Chinese AppStore

Even if it sounds dumb, one way to overcome this issue is two create two separate apps, one for global audience and one for the Chinese AppStore. The former will take advantage of CallKit features whereas the latter will not. The drawback of this approach is that you are now required to make two separate Apps, and well you know the drill... two AppStore connect pages, two binaries, #ifdef preprocessor flags scattered throughout your code base.

#### Disable CallKit for all users in any country

In order to disable CallKit for all users you must initialise the BandyerSDK with CallKit disabled. This is the most restrictive solution because it disables CallKit for any user using your app, and because your app cannot take advantage of all the great features of CallKit. Take a look at the [Opt-out CallKit section](#opt-out-callkit) of this guide for an example of how to disable the SDK CallKit integration. 
Beware, you are going to face an App review rejection even if you disabled CallKit in your app unless you explicitly tell the app reviewers how CallKit functionality is disabled in your app when the app is running on devices in China.

### App review rejection

In case your app build has been rejected by the AppStore reviewers because of CallKit, don't panic, it is likely you are going to have the possibility to reply to the reviewers explaining how you have disabled CallKit in your app for the Chinese audience. For further information take a look at [this link from the Apple forums](https://developer.apple.com/forums/thread/103083)

## SDK Configuration

Although linking the **CallKit.framework** should be sufficient to enable support in the SDK, you might need to customize the system call UI, to do that you should provide your custom data to the SDK Configuration object. We will show you how to do it in the code section below.
Let's pretend, we are configuring the Bandyer SDK in the `UIApplicationDelegate`'s `application:didFinishLaunchingWithOptions:` method. The following snippet of code will help you customize the system call UI:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKConfig *config = [BDKConfig new];
    config.environment = BDKEnvironment.production;

    //On iOS 10 and above this statement is not needed, the default configuration object
    //enables CallKit by default, it is here for completeness sake    
    config.callKitEnabled = YES;
    
    //The following statement is going to change the name of the app that is going to be shown by the system call UI.
    //If you don't set this value during the configuration, the SDK will look for to the value of the 
    //CFBundleDisplayName key (or the CFBundleName, if the former is not available) found in your App Info.plist 
    config.nativeUILocalizedName = @"My wonderful app";

    //The following statement is going to change the ringtone used by the system call UI when an incoming call
    //is received. You should provide the name of the sound resource in the app bundle that is going to be used as 
    //ringtone. If you don't set this value, the SDK will use the default system ringtone.
    config.nativeUIRingToneSound = @"MyRingtoneSound";

    //The following statements are going to change the app icon shown in the system call UI. When the user answers
    //a call from the lock screen or when the app is not in foreground and a call is in progress, the system 
    //presents the system call UI to the end user. One of the buttons gives the user the ability to get back into your
    //app. The following statements allows you to change that icon.
    //Beware, the configuration object property expects the image as an NSData object. You must provide a side 
    //length 40 points square png image.
    //It is highly recommended to set this property, otherwise a "question mark" icon placeholder is used instead.
    UIImage *callKitIconImage = [UIImage imageNamed:@"callkit_icon"];
    config.nativeUITemplateIconImageData = UIImagePNGRepresentation(callKitIconImage);

    //The following statement is going to tell CallKit the app supports email address as handles for contacts
    //For a complete list of handle types see https://developer.apple.com/documentation/callkit/cxhandletype?language=objc
    config.supportedHandleTypes = [NSSet setWithObject:@(CXHandleTypeEmailAddress)];
    
    //The following statement is going to tell the BandyerSDK which handle provider must use to translate caller or callee user alias into CXHandle objects
    //CXHandle objects are used by CallKit to show user information in the system UI when a call is in progress
    config.handleProvider = [MyHandleProvider new];

    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];

    return YES;
}

```
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    let config = BDKConfig()
    config.environment = .production
        
    //On iOS 10 and above this statement is not needed, the default configuration object
    //enables CallKit by default, it is here for completeness sake
    config.isCallKitEnabled = true
        
    //The following statement is going to change the name of the app that is going to be shown by the system call UI.
    //If you don't set this value during the configuration, the SDK will look for to the value of the
    //CFBundleDisplayName key (or the CFBundleName, if the former is not available) found in your App Info.plist
        
    config.nativeUILocalizedName = "My wonderful app"
        
    //The following statement is going to change the ringtone used by the system call UI when an incoming call
    //is received. You should provide the name of the sound resource in the app bundle that is going to be used as
    //ringtone. If you don't set this value, the SDK will use the default system ringtone.
        
    config.nativeUIRingToneSound = @"MyRingtoneSound";
        
    //The following statements are going to change the app icon shown in the system call UI. When the user answers
    //a call from the lock screen or when the app is not in foreground and a call is in progress, the system
    //presents the system call UI to the end user. One of the buttons gives the user the ability to get back into your
    //app. The following statements allows you to change that icon.
    //Beware, the configuration object property expects the image as an NSData object. You must provide a side
    //length 40 points square png image.
    //It is highly recommended to set this property, otherwise a "question mark" icon placeholder is used instead.
        
    let callKitIcon = UIImage(named: "callkit-icon")
    config.nativeUITemplateIconImageData = callKitIcon?.pngData()

    //The following statement is going to tell CallKit the app supports email address as handles for contacts
    //For a complete list of handle types see https://developer.apple.com/documentation/callkit/cxhandle/handletype
    let handleTypes: Set<NSNumber> = [NSNumber(value: CXHandle.HandleType.emailAddress.rawValue)]
    config.supportedHandleTypes = handleTypes
        
    //The following statement is going to tell the BandyerSDK which handle provider must use to translate caller or callee user alias into CXHandle objects
    //CXHandle objects are used by CallKit to show user information in the system UI when a call is in progress
    config.handleProvider = MyHandleProvider()

    BandyerSDK.instance().initialize(withApplicationId: "YOUR_APP_ID", config: config)
                
    return true
}
```
### Localized App Name

In order to show a localized application name in the system UI, you should provide a value to the "nativeUILocalizedName" property of the BandyerSDK config object. For example if you provide "My Wonderful App" to that property like in the following code:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]

    config.nativeUILocalizedName = @"My Wonderful App";

    [...]   
}
``` 

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {       
    [...]
    
    config.nativeUILocalizedName = "My Wonderful App"
    
    [...] 
}
```

When an incoming call or an outgoing call is in progress the system UI will be presented like this:

![CallKit Localized App Name](img/callkit-configuration-localized-app-name.png)

### App Icon

When a call is in progress and the system UI is presented, the user has the ability to return to your application touching an a button on the right egde of the screen identified by the name of your App. By default the system doesn't show an icon for that button, and it looks very weird as you can see in the image below

![CallKit App Icon 1](img/callkit-app-icon-no-image.png)

If you want to show an icon for that button, you must tell the BandyerSDK which image must be shown, like so:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]

    UIImage *callKitIconImage = [UIImage imageNamed:@"callkit-icon"];
    config.nativeUITemplateIconImageData = UIImagePNGRepresentation(callKitIconImage);

    [...]   
}
```
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {       
    [...]
    
    let callKitIcon = UIImage(named: "callkit-icon")
    config.nativeUITemplateIconImageData = callKitIcon?.pngData()
    
    [...] 
}
```

> Beware you must provide the raw png data of a 40 points square image. The alpha channel of the image will be used to create a white mask for the native system UI. For more info head over to https://developer.apple.com/documentation/callkit/cxproviderconfiguration/2274376-icontemplateimagedata.

This is the final result when an icon is provided:

![CallKit App Icon 2](img/callkit-app-icon-with-image.png)

### Custom ringtone

When an incoming call is received CallKit will play the default system ringtone based on user preferences on the device. If you want to play a different ringtone anytime an incoming call is received you can do so providing the name of the file to reproduce found in your Application Main Bundle.


```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]

    config.nativeUIRingToneSound = @"MyRingtoneSound";

    [...]   
}
``` 

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {       
    [...]
    
    config.nativeUIRingToneSound = "MyRingtoneSound"
    
    [...] 
}
```

### Contact Handles

Bandyer SDKs are designed to work with the bare minimum information about a user, this means that user contact information like first name, last name, email and so on, are not available in the SDK. We refer to a user in the Bandyer platform through hers/his "user alias", which is an alphanumeric string unique within a company (you can think of it as a slug). This approach has the advantage that we don't store any user information on our back-end, nor we send user's information on the network, but it has one drawback, whenever the end user has to be presented with contact information about another user, the only information when can show her/him is an "user alias". This holds also true for [CallKit][callkit-doc-ref]. Whenever the system call UI is presented to the end-user, we must provide it an handle object that has the purpose (in CallKit land) of identifying a contact in the end-user's address book.

The following image will show how the system looks like if you don't provide an handle provider to the SDK

![CallKit Handle Provider 1](img/callkit-handle-default.png)

If you look at the name of the caller in the image above, you'll see that instead of the caller name a weird id appears.

#### TL;DR

[CallKit][callkit-doc-ref] needs [CXHandle][cxhandle-doc-ref] objects to identify a contact inside the end-user address book. When an incoming or outgoing call is going to be processed by [CallKit][callkit-doc-ref], the Bandyer SDK must provide those [CXHandle][cxhandle-doc-ref] objects to it. In order to create [CXHandle][cxhandle-doc-ref] objects with meaningful user information, the SDK must be provided an object that is able to create [CXHandle][cxhandle-doc-ref] objects from "user aliases". The [BCXHandleProvider][bcxhandleprovider-doc-ref] protocol serves this purpose. You should create or provide an instance of an object conforming to this protocol when the SDK is being configured. 
Here we are going to show you how to configure the sdk and how a possible implementation of the [BCXHandleProvider][bcxhandleprovider-doc-ref] looks like.

```objective-c

//The application delegate method where we are going to config the sdk
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKEnvironment *env = BDKEnvironment.production;
    BDKConfig *config = [BDKConfig new];
    config.environment = env;
    
    //Previous configuration code [...]
	
    //This statement is needed to inform CallKit which kind of CXHandle types it should expect
    config.supportedHandleTypes = [NSSet setWithArray:@[@(CXHandleTypeEmailAddress), @(CXHandleTypeGeneric)]]

    //Here we are pretending an HandleProvider class exists and conforms to BCXHandleProvider protocol. The instance provided to the SDK will be used when the system call UI must be shown to the end-user. 
    config.handleProvider = [[HandleProvider alloc] init];
	
    //Then we initialize the SDK as shown in the "Getting Started" guide.
    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];

    return YES;
}

//Here we create a dummy object showing you how an HandleProvider can be implemented

@interface HandleProvider : NSObject <BCXHandleProvider>

//Let's pretend this object allow us to access some kind of storage service
@property (nonatomic, strong) id storage;

@end

@implementation HandleProvider

- (void)handleForAliases:(nullable NSArray<NSString *> *)aliases
        completion:(nonnull void (^)(CXHandle *_Nonnull))completion
{
    CXHandle *handle = nil;
    NSMutableArray *contacts = [NSMutableArray array];

    for (NSString *alias in aliases)
    {
        //Here we fetch the contact object identified by "alias" from the storage service
        Contact *c = [self.storage fetchContact:alias];
        [contacts addObject:c];
    }

    NSMutableArray *handles = [NSMutableArray arrayWithCapacity:contacts.count];

    for (Contact *contact in contacts)
    {
        //Here we store every contact's fullname in an array for later use.
        //We are assuming that every contact has a fullname and any nil value won't be returned by the fullName method
        [handles addObject:contact.fullName];
    }

    //We create a generic handle merging all contacts full name separated by a comma
    handle = [[CXHandle alloc] initWithType:CXHandleTypeGeneric value:[contacts componentsJoinedByString:@", "]];

    //Then we complete the task calling the completion block
    completion(handle);
}

@end

```
> Beware, the `handleForAliases:completion:` method is called on a background queue, you should take that into account if you need to access resources that have threading concerns.

This is the final result when you implement a custom handle provider:

![CallKit handle provider 2](img/callkit-handle-populated.png)

As you might have noticed, the weird id that was appearing as the caller name is now replaced by a meaningful contact name.

### Video Button

When a call is being performed the native system call UI will show a video button that is enabled only when the call has video support, as you can see in the image below.

![CallKit video button](img/callkit-app-icon-with-image.png)
 
If the user taps the button a SiriKit Intent is generated and forwarded to your App delegate. In order to enable the video in the call you must forward the received Siri intent to the BandyerSDK call view controller.

> Beware, SiriKit has changed its public api on iOS 13.0. In iOS 10.0 till iOS 13.0 you will receive an [NSUserActivity][nsuseractivity-doc-ref] containing an interaction object that carries a [INStartVideoCallIntent][instartvideocallintent-doc-ref] object whereas starting from iOS 13.0 the interaction object will carry a [INStartCallIntent][instartcallintent-doc-ref]. If your app has a minimum deployment target lower than iOS 13.0 it is likely you are going receive an [INStartVideoCallIntent][instartvideocallintent-doc-ref] even on iOS 13.0 anyway.

The following code will show you how to handle those intents.

```objective-c

#import <Intents/Intents.h>
#import <Bandyer/Bandyer.h>

#import "AppDelegate.h"

@interface AppDelegate ()

@property (nonatomic, strong) BDKCallWindow *callWindow;

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [...]

    return YES;
}

- (BOOL)application:(UIApplication *)application continueUserActivity:(NSUserActivity *)userActivity restorationHandler:(void (^)(NSArray<id <UIUserActivityRestoring>> *__nullable restorableObjects))restorationHandler
{
    //When System call ui is shown to the user, it will show a "video" button if the call supports it.
    //The code below will handle the siri intent received from the system and it will hand it to the call view controller
    //if the controller is presented

    if (@available(iOS 13.0, *))
    {
        if ([userActivity.interaction.intent isKindOfClass:INStartCallIntent.class])
        {
            [self.callWindow handleINStartCallIntent:(INStartCallIntent *) userActivity.interaction.intent];

            return YES;
        } else if ([userActivity.interaction.intent isKindOfClass:INStartVideoCallIntent.class])
        {
            [self.callWindow handleINStartVideoCallIntent:(INStartVideoCallIntent *) userActivity.interaction.intent];
            
            return YES;
        }
    } else
    {
        if (@available(iOS 10.0, *))
        {
            if ([userActivity.interaction.intent isKindOfClass:INStartVideoCallIntent.class])
            {
                [self.callWindow handleINStartVideoCallIntent:(INStartVideoCallIntent *) userActivity.interaction.intent];

                return YES;
            }
        }
    }

    return NO;
}


@end
```

```swift
import UIKit
import Bandyer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?
    var callWindow: CallWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        [...]        
        return true
    }    
}

extension AppDelegate {
    func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
        //When System call ui is shown to the user, it will show a "video" button if the call supports it.
        //The code below will handle the siri intent received from the system and it will hand it to the call view controller
        //if the controller is presented

        if #available(iOS 13.0, *) {
            guard let callController = callWindow?.rootViewController as? CallViewController else {
                return false
            }
            
            if let startCallIntent = userActivity.interaction?.intent as? INStartCallIntent {
				callController.handle(startCallIntent: callIntent)
				return true
            } 
            
            if let videoCallIntent = userActivity.interaction?.intent as? INStartVideoCallIntent {
				callController.handle(startVideoCallIntent: videoCallIntent)
				return true
            }
            
            return false
        } else {
            if #available(iOS 10.0, *) {
                guard let videoCallIntent = userActivity.interaction?.intent as? INStartVideoCallIntent else {
                    return false
                }
                guard let callController = callWindow?.rootViewController as? CallViewController else {
                    return false
                }

                callController.handle(startVideoCallIntent: videoCallIntent)
                return true
            }
        }

        return false
    }
}
```


## Opt-out CallKit

If you choose to opt-out CallKit altoghether, you can do so telling the BandyerSDK to not use CallKit during the SDK initialization. The "callKitEnabled" property on [BDKConfig][bdkconfig-doc-ref] class serves this purpose.

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    config.callKitEnabled = NO;
}
```
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    config.isCallKitEnabled = false
}
```  

> If your app is targeting iOS 9.0 CallKit support is not available. CallKit framework is available from iOS 10.0.  

## Sample apps

We created two sample apps, one in [objective-c][objective-c-sample] and one in [swift][swift-sample] to show you how to integrate the BandyerSDK in your app with CallKit support enabled.

## Where to go from here

Now that you have configured your app to handle CallKit you should take a look at our VoIP notifications guide which will show you how to integrate VoIP nofications enabling your app to receive calls even when the app is suspended or in background. 

## What's next

* [VoIP notifications](https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/VOIP-notifications)

[callkit-doc-ref]: https://developer.apple.com/documentation/callkit
[cxhandle-doc-ref]: https://developer.apple.com/documentation/callkit/cxhandle
[bcxhandleprovider-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Protocols/BCXHandleProvider.html
[nsuseractivity-doc-ref]: https://developer.apple.com/documentation/foundation/nsuseractivity
[instartvideocallintent-doc-ref]: https://developer.apple.com/documentation/sirikit/instartvideocallintent
[instartcallintent-doc-ref]: https://developer.apple.com/documentation/sirikit/instartcallintent
[bdkconfig-doc-ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKConfig.html
[objective-c-sample]: https://github.com/Bandyer/Bandyer-iOS-SDK-Samples/tree/master/CallKit-Voip-Example
[swift-sample]: https://github.com/Bandyer/Bandyer-iOS-SDK-Samples-Swift/tree/master/CallKit-Voip-Example