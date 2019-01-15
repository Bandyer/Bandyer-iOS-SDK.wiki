# Requirements

BandyerSDK requires **iOS 9.0** and above.
All frameworks contained in this repository are Fat dynamic frameworks.

Several third-party open source libraries are used within BandyerSDK, including:

1. [Socket.IO-Client-Swift](https://github.com/socketio/socket.io-client-swift) version >= 13.4
2. [Starscream](https://github.com/daltoniam/starscream) version >= 3.0.2

The following Cocoa frameworks must be linked into the application target for proper compilation:

1. **AVFoundation.framework**
1. **UIKit.framework**
1. **SystemConfiguration.framework**
1. **CoreGraphics.framework**
1.	**Foundation.framework**

And the following linker flags must be set:

1. **-ObjC**
1. **-all_load**

The **CallKit.framework** is an optional dependency (weak framework). This means the SDK will be linked into your app and run without any issue even if **CallKit.framework** is not available, but you won't be able to take advantage of `CallKit` features and the seamless integration of your app in the iOS system.
It does worth noting that `CallKit` framework is available since iOS 10.0, so if you are building your App against iOS 9.0 SDK or you are running your app on an iOS 9.0 device, `CallKit` framework is not going to be available.

## Camera and Microphone Permissions

Camera and Microphone permissions system alerts are prompted to the user automatically the first time the SDK is accessing camera or microphone devices. If you want to have more control about when those system alerts are prompted to the user, you must take care of that before the SDK view controller is presented to the user. **Beware**, your app **Info.plist** must contain `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` keys along with the associated localized string messages that will be prompted to the user. Failing to do so will result in an app crash when the framework will try to capture video frames from the camera or audio frames from the microphone.

## ARC

BandyerSDK uses ARC.

## Bitcode

The WebRTC framework available in this repository doesn't include bitcode. Even though bitcode is supported by the upstream, Google source code builder produces ~700Mb binary with enabled bitcode, so it's hardly possible to distribute it as a framework that's why bitcode is disabled.

Make sure to disable bitcode for your project: Go to your project's settings and find the Build settings tab, check All and search for bitcode, then set it to No.

## Supported Architectures

1. **arm**
1. **arm64**
1. **x64**
1. **x86** 

## Swift

Socket.IO and Starscream are written in Swift, if your project doesn't contain any swift code swift standard libraries must be embedded anyway. To embed swift standard libraries go to your project's settings and find the Build settings tab then search for "Always Embed Swift Standard Libraries" and set it to YES. At the time this document is redacted the Swift version supported by those libraries is 4.0.
