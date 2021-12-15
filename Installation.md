The following guide will help you installing the Kaleyra Video iOS SDK in your app. Several installation methods are supported. [Cocoapods](http://cocoapods.org) is the most straightforward way to add the SDK to your project. 

## Table of contents:

- [Cocoapods](#cocoapods)
- [Carthage](#carthage)
- [Manual installation](#manual-installation)

## Cocoapods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```
If you're new to CocoaPods, the website contains lots of helpful [documentation](http://docs.cocoapods.org).

### BandyerSDK 2.x

To integrate the latest SDK version into your Xcode project using Cocoapods, specify it in your `Podfile`:

```ruby
platform :ios, '10.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'Bandyer', ~> '2.5'
end
```

Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install --repo-update
```

### BandyerSDK 1.x

To integrate an older SDK version into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
platform :ios, '9.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'Bandyer', '1.7.3'
end
```

Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install --repo-update
```

## Carthage

The Kaleyra Video iOS SDK supports installation through Carthage dependency manager. If you are new to [Carthage][carthage] we strongly suggest you to take a look at its [documentation][carthage-doc] before continuing reading this chapter.

### BandyerSDK 2.x

Carthage does not support shipping beta versions out of the box. As soon as the BandyerSDK 2.0 version is stable we will add a chapter to this guide.

### BandyerSDK 1.x

In order to add the BandyerSDK to your app using [Carthage][carthage], you must update your Cartfile adding the following directive replacing "version" with the actual version you are interested in:

```
github "bandyer/bandyer-ios-sdk" ~> version
```

Then, once the Cartfile has been updated, you must tell carthage to checkout the Bandyer framework from terminal:

```bash
# Move to your project root directory, where the Cartfile is located, then run the following command:
$ carthage update --platform iOS
```
> If you see the following message: "Dependency "bandyer-ios-sdk" has no shared framework schemes for any of the platforms: iOS" when carthage has finished updating don't worry, it's not an issue.

As with all frameworks included with [Carthage][carthage], you must also update the "FRAMEWORK_SEARCH_PATHS" build variable of your target telling Xcode where to look for additional frameworks. You must also embed the previously downloaded **Bandyer.framework** and the **WebRTC.framework** in your application target, otherwise you will get a runtime error whenever you try to launch your app. These steps however are required for any dynamic framework and are explained in detail in [Carthage documentation][carthage-doc], so we are not going to 
bothering you with a step by step guide.

## Manual Installation

1. Clone or download the SDK
2. Then drag and drop the following frameworks into you XCode project
  	* `Bandyer.framework`
	* `WebRTC.framework`

3. Then drag and drop the following projects into your XCode project: 
	* `Socket.IO-Client-Swift`
	* `Starscream`
	* `TwilioChatClient`

4. In your project's build configuration (Go to your project's settings and find the "Build Phases" tab, then in the "Target Dependencies" section) add the following frameworks:
	* `Socket.IO-Client-Swift`
	* `Starscream` 
 	* `TwilioChatClient`
	  
5. Then find the "General" tab and under the "Embedded Binaries" section add:
  	* `Bandyer.framework`
	* `WebRTC.framework`
	* `Socket.IO-Client-Swift`
	* `Starscream`
 	* `TwilioChatClient`

6. In the "Linked Frameworks and libraries" section add:
	* `Foundation.framework`
	* `UIKit.framework`
	* `AVFoundation.framework`
	* `SystemConfiguration.framework`
	* `MobileCoreServices.framework`
	* `WebKit.framework`
	* `MediaPlayer.framework`
	* `CoreGraphics.framework`
	* `CoreMedia.framework`
	* `CoreImage.framework`
	* `CoreServices.framework`
	* `Photos.framework`
	* `Security.framework`
	* `CallKit.framework`
	* `Intents.framework` 
	* `PushKit.framework`
	* `ReplayKit.framework`
	
7. In the "Build Settings" tab, check that **Enable bitcode** is set to **NO**, and if your app doesn't contain any swift code, set **Always Embed Swift Standard Libraries** to **YES**.

8. Last thing, **Bandyer.framework**, **WebRTC.framework** are Fat frameworks and they contain x86 and x64 slices that must be **removed** before submitting your app to the App Store, otherwise your binary won't pass through the AppStore validation checks, and your binary **will be rejected**. 
For an example of how to remove unsupported architecture see https://dzone.com/articles/creating-a-universal-framework-in-xcode-9

[carthage]: https://github.com/Carthage/Carthage
[carthage-doc]: https://github.com/Carthage/Carthage/tree/master/Documentation