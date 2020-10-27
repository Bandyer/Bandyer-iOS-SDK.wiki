## Table of contents

- [Platforms](#platforms)
- [Swift](#swift)
- [Frameworks](#frameworks)
- [Permissions](#permissions)
- [ARC](#arc)
- [Bitcode](#bitcode)
- [Architectures](#architectures)

## Platforms

The Bandyer SDK supports iOS platform only. It requires **iOS 9.0** and above.

## Swift

The BandyerSDK uses Swift 5.1. 

### Objective-c apps

The BandyerSDK is a mix of Objective-c and Swift code, this means that even if your application is written entirely in Objective-c you must embed Swift standard libraries in your app, otherwise the dynamic linker will fail when launching your app. 

### Swift compatibility

As you might already know, Swift has reached ABI stability in version 5.0 (ABI stability enables libraries compiled with different compilers to talk to each other at runtime) but it has reached Module Stability only in version 5.1 which is still in its early stages. Before Module stability (altought this still holds true if the module is not compiled with library evolution flag) Swift modules compiled against a certain compiler version could not talk to other modules compiled against a different compiler version leading to the famous "Module compiled with Swift X cannot be imported by the Swift Y compiler" error. BandyerSDK binary framework is compiled with library evolution flag enabled from version **1.3.0**. Library evolution is always **forward compatible** but **NOT backward compatible**, this means that if you are using the same compiler used to build the BandyerSDK or a newer one you should not have any issue while importing the Bandyer module, otherwise if you are using an older compiler with respect to the one used to build the Bandyer module, you won't be able to import it. 

#### Forward compatible versions

Below you will find a table specifying which version of the Bandyer module has been compiled with library evolution enabled along with the compiler version used to compile it.

| Bandyer Module version | Swift version | Swift compiler version | Xcode version | 
|------------------------|---------------|------------------------|---------------|
| 1.7.3                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.7.2                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.7.1                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.7.0                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.6.0                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.5.0                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.4.0                  | 5.1           | 5.1.3                  | 11.3.1        |
| 1.3.0                  | 5.1           | 5.1.2                  | 11.2.1        |

#### Compiler specific versions

Below you will find a table specifying which Bandyer versions have not been compiled with library evolution. This means each module version can be imported in modules compiled against the same compiler version

| Bandyer Module version | Swift version |  Xcode version | 
|------------------------|---------------|----------------|
| 1.2.2                  | 5.1           | 11.1           |
| 1.2.1                  | 5.1           | 11.1           |
| 1.2.1                  | 5.1           | 11.1           |
| 1.2.0                  | 5.1           | 11.0           |

#### Swift free versions

All versions starting from **1.0.0** to **1.1.1** do not contain any Swift code


## Frameworks

The Bandyer SDK requires several system frameworks to be linked to your app. If you are using CocoaPods you can skip this chapter altogether. 
The following Cocoa frameworks must be linked into the application target for proper compilation:

1. **Foundation.framework**
1. **UIKit.framework**
1. **AVFoundation.framework**
1. **SystemConfiguration.framework**
1. **MobileCoreServices.framework**
1. **WebKit.framework**
1. **MediaPlayer.framework** 
1. **CoreGraphics.framework**
1. **CoreMedia.framework**
1. **CoreImage.framework**
1. **CoreServices.framework**
1. **Photos.framework**
1. **Security.framework**
1. **PushKit.framework** (needed if you want to support VoIP push notifications feature)

The SDK also requires you to link your app against the following frameworks if you want to take advantage of CallKit and VoIP Push notifications in your app:

1. **CallKit.framework** (needed if you want to support CallKit features)
2. **Intents.framework** (needed if you want to support CallKit features)

> BandyerSDK is linked with weak references to **CallKit.framework**. If you want to enable **CallKit.framework** you must link that framework strongly in your app. 

Several third-party libraries are used within BandyerSDK, and must be linked and referenced in order to make your app compile and link without errors:

1. [Socket.IO-Client-Swift][socket-io] version >= 15.1
2. [Starscream][starscream] version >= 3.1.0
3. [TwilioChatClient][twilio] version >= 2.6.2

## Permissions

The Bandyer SDK requires Camera and Microphone permissions. Camera and Microphone permissions system alerts are prompted to the user automatically the first time the SDK is accessing camera or microphone devices. If you want to have more control about when those system alerts are prompted to the user, you must take care of that before the SDK view controller is presented to the user. 
**Beware**, your app **Info.plist** must contain `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` keys along with the associated localized string messages that will be prompted to the user. Failing to do so will result in an app crash when the framework will try to capture video frames from the camera or audio frames from the microphone. You might also need to add the `NSPhotoLibraryUsageDescription` key along with the associated localized string message to your app **Info.plist** file if you are targeting iOS 10.0 or below.
For more information head over to our [permission guide][permission-guide]

## ARC

The Bandyer SDK uses ARC.

## Bitcode

The Bandyer SDK is compiled **without** bitcode support. This means you **must disable** bitcode support in your app too.

The WebRTC framework available in this repository doesn't include bitcode. Even though bitcode is supported by the upstream, Google source code builder produces ~700Mb binary with enabled bitcode, so it's hardly possible to distribute it as a framework that's why bitcode is disabled.

Make sure to disable bitcode for your project: Go to your project's settings and find the Build settings tab, check All and search for bitcode, then set it to No.

## Supported Architectures

1. **arm**
1. **arm64**
1. **arm64e**
1. **armv7**
1. **armv7s**
1. **x64**
1. **x86** 

> WARNING, **Bandyer** is a Fat dynamic framework. It contains slices for x86 and x64 architectures. If you are submitting your app to the Apple App Store, you must make sure to remove the x86 and x64 architectures slices from the **Bandyer** framework embedded in your binary, otherwise your binary will be rejected because contains unsupported architectures.  


[socket-io]: https://github.com/socketio/socket.io-client-swift
[starscream]: https://github.com/daltoniam/starscream
[twilio]: https://www.twilio.com/chat
[permission-guide]: https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Device-Permissions
