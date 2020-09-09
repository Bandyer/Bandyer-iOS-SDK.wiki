The UI components are customizable by using the [BDKTheme][1] object.

## Table of contents:

- [Overview](#overview)
- [Usage](#usage)
- [Dark mode](#dark-mode)

## Overview

BandyerSDK let change several UI properties allowing 
brand our UI as needed. The key is to use the [BDKTheme][1] object that exsposes all the possible customization. 

In this guide you will find a one to one correspondance between [BDKTheme][1] properties and the UI elements.


## Usage

To let brand our UI there are two options:

- **Override the needed properties of the BDKTheme  default instance**
- **Initialize and instance of BDKTheme class and use it to configure the Bandyer view controllers**

The first option will set the global properties of the [BDKTheme][1] class, so every Bandyer view controller will use the given values and all the UI components will change. For example, you can do it inside your `AppDelegate` implementation:

```objective-c
@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{   
	//This will set to all Bandyer view controllers the main view background color as systemYellow color.
    BDKTheme.defaultTheme.primaryBackgroundColor = UIColor.systemYellowColor;
    return YES;
}

@end
```

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        //This will set to all Bandyer view controllers the main view background color as systemYellow color.
        BDKTheme.default().primaryBackgroundColor = .systemYellow
        return true
    }
}
```

With the second option is possible to change UI only of the desired view controller. Each view controller configuration object ([BDKCallViewControllerConfiguration][2] and [ChannelViewControllerConfiguration][3]) provides at least one theme property. Setting this property will lead to the desired UI customization. 

The next sections will show you the mapping between theme properties and UI elements for each Bandyer view controller.

### Call

To brand the BDKCallViewController you have to set the `callTheme` property of [BDKCallViewControllerConfiguration][2] and give the configuration to the [BDKCallViewController][4] or [CallWindow][5] instances before the view is loaded.

//image 

### File sharing

To brand the File sharing view controller you have to set the `fileSharingTheme` property of [BDKCallViewControllerConfiguration][2] and give the configuration to the [BDKCallViewController][4] or [CallWindow][5] instances before the view is loaded.

//image 

### Whiteboard

To brand the Whiteboard view controller you have to set the `whiteboardTheme` property of [BDKCallViewControllerConfiguration][2] and give the configuration to the [BDKCallViewController][4] or [CallWindow][5] instances before the view is loaded.

//image 

### Text editor

To brand the whiteboard Text editor view controller you have to set the `whiteboardTextEditorTheme` property of [BDKCallViewControllerConfiguration][2] and give the configuration to the [BDKCallViewController][4] or [CallWindow][5] instances before the view is loaded.

//image 

### Chat channel

To brand the [ChannelViewController][6] you have to set the `theme` property of [ChannelViewControllerConfiguration][3] and give the configuration to the view controller instance before the view is loaded.

<p align="center">
    <img src="img/ui_customization_chat.png" />

## Dark mode

Starting from iOS 13, Apple introduces [Dark Appearance][7]. We support it as well, let you set the BDKTheme colors properties and allocate them using the OS [dynamicProvider][8] initalizer.

Inside next code snippets you can find an example of how to dynamically init a UIColor instance.

```objective-c
 UIColor *dynamicColor =  [[UIColor alloc] initWithDynamicProvider:^UIColor *(UITraitCollection *traitCollection) {
     switch (traitCollection.userInterfaceStyle) {
         case UIUserInterfaceStyleDark:
             return UIColor.blueColor;
         default:
             return UIColor.redColor;
     }
 }];
        
BDKTheme.defaultTheme.accentColor = dynamicColor;
```

```swift
let dynamicColor = UIColor { traitCollection -> UIColor in
    switch traitCollection.userInterfaceStyle {
        case .dark:
            return .blue
        default:
            return .red
     }
 }
            
BDKTheme.default().accentColor = dynamicColor
```

The following screenshots show you the different appearance of all Bandyer view controllers in both Light and Dark mode.

### Call

//images

### File sharing

//images

### Whiteboard

//images

### Text editor

//images

### Chat channel

//images

[1]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKTheme.html
[2]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewControllerConfiguration.html
[3]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewControllerConfiguration.html
[4]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewController.html
[5]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/CallWindow.html
[6]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewController.html
[7]: https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/dark-mode
[8]: https://developer.apple.com/documentation/uikit/uicolor/3238041-init
