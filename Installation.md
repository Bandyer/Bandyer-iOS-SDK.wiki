The following guide will help you installing the BandyerSDK in your app. Several installation methods are supported. [CocoaPods](http://cocoapods.org) is the most straightforward way to add the SDK to your project. 

## Table of contents:

- [Cocoapods](#cocoapods)
- [Manual installation](#manual-installation)

## Cocoapods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```
If you're new to CocoaPods, the website contains lots of helpful [documentation](http://docs.cocoapods.org).

To integrate the SDK into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
platform :ios, '9.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'BandyerSDK', :git => 'https://github.com/Bandyer/Bandyer-iOS-SDK.git'
end
```

> The SDK podspec is not in the cocoapods trunk at the moment

Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install
```

## Manual Installation

1. Clone or download the SDK
2. Then drag and drop the following frameworks into you XCode project
  	* `BandyerSDK.framework`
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
  	* `BandyerSDK.framework`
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
	
7. The following frameworks are also needed if you want to support CallKit in your app:
	* `CallKit.framework` (if you want CallKit integration, iOS 10.0 and above only)
	* `Intents.framework` 

8. The following framework is needed if you want to support VoIP push notifications in your app: 
	* `PushKit.framework`
	
9. In the "Build Settings" tab, check that **Enable bitcode** is set to **NO**, and if your app doesn't contain any swift code, set **Always Embed Swift Standard Libraries** to **YES**.

10. Last thing, **BandyerSDK.framework**, **WebRTC.framework** are Fat frameworks and they contain x86 and x64 slices that must be **removed** before submitting your app to the App Store, otherwise your binary won't pass through the AppStore validation checks, and your binary **will be rejected**. 
For an example of how to remove unsupported architecture see https://dzone.com/articles/creating-a-universal-framework-in-xcode-9
