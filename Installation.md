The following guide will help you installing the Kaleyra Video iOS SDK in your app. Several installation methods are supported. [Cocoapods](http://cocoapods.org) is the most straightforward way to add the SDK to your project. 

## Table of contents:

- [Swift package manager](#swift-package-manager)
- [Cocoapods](#cocoapods)
- [Carthage](#carthage)
- [Manual Installation for XCFramework](#manual-installation-for-xcframework)
- [Manual installation for FAT framework](#manual-installation-for-fat-framework)

## Swift package manager

Starting from 3.7.0 version the SDK supports Swift package manager. 

<details>

<summary>Step by step guide</summary>

In order to add the package to your app, open Xcode then select the project file in the project navigator panel, then select your project in the editor sidebar on the left, finally select the "Package Dependencies" tab:

![Image showing how to add an spm package using Xcode user interface](img/installation/spm-1.png)

Once you are done with the steps above, you can add a new package to your project by clicking on the "+" icon. Xcode will prompt you to select the package you want to add to the project.

Copy the following URL in the search field: 

```
https://github.com/KaleyraVideo/VideoiOSSDK
```

Then select the dependency rule you prefer.

![Image showing how to add an spm package using Xcode user interface 2](img/installation/spm-2.png)

</details>

## Cocoapods

<details>

<summary> Cocoapods installation </summary>

You can install [CocoaPods](http://cocoapods.org) with the following command:

```bash
$ gem install cocoapods
```

> If you're new to CocoaPods, the website contains lots of helpful [documentation](http://docs.cocoapods.org) to get you acquainted with it.

</details>

<details>

<summary>Version 4.x</summary>

To integrate the latest major version into your Xcode project using Cocoapods, specify it in your `Podfile`:

```ruby
platform :ios, '15.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'KaleyraVideoSDK', ~> '4.0.0'
end
```

Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install --repo-update
```

</details>

<details>

<summary>Version 3.x</summary>

To integrate the 3.0 SDK version into your Xcode project using Cocoapods, specify it in your `Podfile`:

```ruby
platform :ios, '10.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'Bandyer', ~> '3.1.0'
end
```

Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install --repo-update
```

</details>


### Standalone framework

Starting from version 3.10.2 we are allowing the installation of the Kaleyra Video framework as a standalone framework without the WebRTC framework when using Cocoapods. You are supposed to use this framework only if your app happens to have another framework providing the WebRTC framework in order to avoid conflicts

> [!CAUTION]
> Beware, the WebRTC framework is still needed in order to compile and run the application. Moreover, you are responsible for using a compatible WebRTC module. WebRTC versions starting from M100 and above should be supported.

<details>

<summary>Podfile</summary>

To integrate the standalone SDK version into your Xcode project using Cocoapods, specify it in your `Podfile`:

```ruby
platform :ios, '15.0'
use_frameworks!

target '<YOUR_TARGET_NAME>' do
    pod 'KaleyraVideoSDK/Core', ~> '4.0.0'
end
```
Replace '\<YOUR\_TARGET\_NAME\>' with the name of your App target and then, in the Podfile directory, run the following command:

```bash
$ pod install --repo-update
```

</details>

## Carthage

Starting from version 4, Kaleyra Video drops support for Carthage.

<details>

<summary>Version 3 (legacy)</summary>

The Kaleyra Video iOS SDK supports installation through Carthage dependency manager. If you are new to [Carthage][carthage] we strongly suggest you to take a look at its [documentation][carthage-doc] before continuing reading this chapter.
In order to add the Kaleyra Video SDK to your app using [Carthage][carthage], you must update your Cartfile adding the following directive replacing "version" with the actual version you are interested in:

```
github "bandyer/bandyer-ios-sdk" ~> version
```

Then, once the Cartfile has been updated, you must tell carthage to checkout the Bandyer framework from terminal:

```bash
# Move to your project root directory, where the Cartfile is located, then run the following command:
$ carthage update --use-xcframeworks --platform iOS
```
> If you see the following message: "Dependency "bandyer-ios-sdk" has no shared framework schemes for any of the platforms: iOS" when carthage has finished updating don't worry, it's not an issue.

As with all frameworks included with [Carthage][carthage], you must manually update your project configuration. These steps however are required for any dynamic framework and are explained in detail in [Carthage documentation][carthage-doc], so we are not going to 
bothering you with a step by step guide.

</details>

## Manual Installation

<details>

<summary>XCFramework</summary>

Coming soon...

</details>

<details>

<summary>Fat framework (legacy)</summary>

1. Clone or download the SDK
2. Then drag and drop the following frameworks into you XCode project
  	* `Bandyer.framework`
	* `WebRTC.framework`

3. Then drag and drop the following projects into your XCode project: 
	* `Socket.IO-Client-Swift`  (3.5.0 version and below)
	* `Starscream`  (3.5.0 version and below)

4. In your project's build configuration (Go to your project's settings and find the "Build Phases" tab, then in the "Target Dependencies" section) add the following frameworks:
	* `Socket.IO-Client-Swift` (3.5.0 version and below)
	* `Starscream` (3.5.0 version and below)
	  
5. Then find the "General" tab and under the "Embedded Binaries" section add:
  	* `Bandyer.framework`
	* `WebRTC.framework`
	* `Socket.IO-Client-Swift`  (3.5.0 version and below)
	* `Starscream`  (3.5.0 version and below)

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
	
7. In the "Build Settings" tab, if your app doesn't contain any swift code, set **Always Embed Swift Standard Libraries** to **YES**.

8. Last thing, **Bandyer.framework**, **WebRTC.framework** are Fat frameworks and they contain x86 and x64 slices that must be **removed** before submitting your app to the App Store, otherwise your binary won't pass through the AppStore validation checks, and your binary **will be rejected**. 
For an example of how to remove unsupported architecture see https://dzone.com/articles/creating-a-universal-framework-in-xcode-9

</details>

[carthage]: https://github.com/Carthage/Carthage
[carthage-doc]: https://github.com/Carthage/Carthage/tree/master/Documentation