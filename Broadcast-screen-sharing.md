Starting from version 2.1.0 the BandyerSDK provides support for sharing the user's device screen during a video call. In order to enable the feature in your app, you are required to create an app extension. On iOS, only Broadcast upload app extensions can record the user's device screen, but don't worry we got you covered, in this document we will guide you through the process of creating your broadcast upload app extension and we will show you how you can enable this feature in your app with the BandyerSDK.
The broadcast screen sharing feature is an optional feature, if you don't plan to provide this functionality in your app, you can skip this guide altogheter.

## Table of contents

- [Broadcast upload extension](broadcast-upload-extension)
- [Bandyer Broadcast Extension Framework](bandyer-broadcast-extension-framework)


## Broadcast upload extension

The first thing you must do in order to enable the broadcast screen sharing in your app is to create a Broadcast upload app extension. Open your app project in Xcode and select your app project file in the project navigation panel, then click on the "+" icon in the editor lower left corner like you'd do for adding a new target. 
The following dialog panel should have appear on your screen:

![Add upload extension target](img/broadcast-target-dialog.png)

Select "Broadcast Upload Extension", then click next

![Add upload extension target](img/broadcast-target-dialog-2.png)

Give your extension a name then click "Finish". Congratulations, you have now created an app extension that will be shipped with your app.

## Bandyer Broadcast Extension Framework

The Bandyer **BandyerBroadcastExtension.framework** is a standalone binary framework that enables a bidirectional communication between your Upload extension and the **Bandyer.framework** embedded in your app and viceversa. This framework must be used by your app extension, it will take care of the lifecycle of the extension responding to the extension events and it will communicate with the BandyerSDK embedded in your app coordinating the screen recording broadcasting during a video call.

### Requirements

The **BandyerBroadcastExtension.framework** requires **iOS 12.0** and **Swift 5.1**. The BandyerSDK and the BandyerBroadcastExtension must have compatible versions in order to communicate properly, the following table lists every version of the BandyerSDK and its compatible BandyerBroadcastExtension version

| BandyerSDK  | BroadcastExtensionFramework   |
|-------------|-------------------------------|
|  2.1.0      |  1.0.0                        |
|  2.0.0      |  1.0.0-beta                   |
|  1.x.x      |  Not supported                |

### Installation

The **BandyerBroadcastExtension.framework** must be linked to your app extension and embedded in your app bundle. Several installation methods are supported. Cocoapods is the most straightforward way to add the framework to your project.

#### Cocoapods

Let's pretend you have the following Podfile listing all the dependencies of your app, let's also say your app is called MyApp for simplicity sake:

```ruby
target 'MyApp' do
  use_frameworks!
  platform :ios, '10.0'
  
  pod 'Bandyer', '~> 2.1'
  # A bunch of other depedencies
  
end
```

After you have created your app extension target (let's pretend your target is called "UploadExtension") you should update your Podfile as well:

```ruby
target 'MyApp' do
  use_frameworks!
  platform :ios, '10.0'
  
  pod 'Bandyer', '~> 2.1'
  # A bunch of other depedencies
  
end

target 'UploadExtension' do
  use_frameworks!
  platform :ios, '12.0'
  
  pod 'BandyerBroadcastExtension', '~> 1.0'
end
```

### App group

The BandyerSDK and the BandyerBroadcastExtension must have access to a shared app group in order to be able to communicate. If your app does not have one, you must create it from your account on the Apple developer site or from Xcode.

#### App group entitlement

Open Xcode and select your project file, then in the editor panel select your app target and click on the "Signing and capabilities" tab.

![Target entitlement 1](img/broadcast-entitlement-1.png)

Click on the "+ Capability" and select "App groups", if the "App Groups" entry is not displayed like in the image above, otherwise go to next step.

If you don't have created an App group yet, click on the small "+" icon in the "App groups" entry and follow the Xcode wizard that will guide you through the process of creating an "App group". Once you've done it, the "App groups" entry should list all the app groups associated with your app, make sure at least one is selected. If everything went fine, Xcode should have created an entitlements file, or updated the existing one, adding an app group entry to the file.

![Target entitlement 2](img/broadcast-entitlement-2.png)

Then select the app extension target and do the same thing for this target, this time tough you should not create the app group because one has been already created. Again, if everything went fine, Xcode should have created another entitlement file, this time for the app extension, listing the app group entry.


[apple-developer-site]: https://developer.apple.com