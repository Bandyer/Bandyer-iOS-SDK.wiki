
## Table of contents:

- [Overview](#overview)
- [Usage](#usage)
	- [Call](#call)
	- [File sharing](#file-sharing)
	- [Whiteboard](#whiteboard)
	- [Chat](#chat)
	- [In-app notifications](#in-app-notifications) 
- [Dark mode](#dark-mode)
- [What's next](#whats-next)

## Overview

BandyerSDK let change several UI properties allowing brand our UI as needed. The key is to use the [BDKTheme][theme_doc_ref] object that exsposes all the possible customization. 

In this guide you will find a one to one correspondance between [BDKTheme][theme_doc_ref] properties and the UI elements.


## Usage

To let brand our UI there are two options:

- **Override the needed properties of the BDKTheme  default instance**
- **Initialize and instance of BDKTheme class and use it to configure the Bandyer view controllers**

The first option will set the global properties of the [BDKTheme][theme_doc_ref] class, so every Bandyer view controller will use the given values and all the UI components will change. For example, you can do it inside your `AppDelegate` implementation:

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

With the second option is possible to change UI only of the desired view controller. Each view controller configuration object ([BDKCallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and [ChannelViewControllerConfiguration][channel_view_controller_configuration_doc_ref]) provides at least one theme property. Setting this property will lead to the desired UI customization. 

The next sections will show you the mapping between theme properties and UI elements for each Bandyer view controller.

### Call

To brand the BDKCallViewController you have to set the `callTheme` property of [BDKCallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [BDKCallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
   <img src="img/ui_customization_call_nav_bars.png" />
	<em align="center">Different navigation bar scenarios during a call</em>
</p>
    
<p align="center">
    <img src="img/ui_customization_call_user_placeholder.png" />
	 <em align="center">User placeholder during audio only call</em>
</p>
 
 <p align="center">
    <img src="img/ui_customization_call_preview_unavailable.png" />
	 <em align="center">Device camera not available</em>
 </p>
 
<p align="center">
	 <img src="img/ui_customization_call_reconnecting.png" />
	 <em align="center">Reconnection in progress</em>
</p>	 
	 

### File sharing

To brand the File sharing view controller you have to set the `fileSharingTheme` property of [BDKCallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [BDKCallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

 <p align="center">
    <img src="img/ui_customization_file_share_empty_pages.png" />
 	 <em align="center">Upload / Download controller without items</em>
 </p>
 
 <p align="center">
    <img src="img/ui_customization_file_share_pages_with_elements.png" />
 	 <em align="center">Upload / Download controller with an item</em>
 </p>
 

### Whiteboard

To brand the Whiteboard view controller you have to set the `whiteboardTheme` property of [BDKCallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [BDKCallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
    <img src="img/ui_customization_whiteboard.png" />
</p>

#### Text editor

To brand the whiteboard Text editor view controller you have to set the `whiteboardTextEditorTheme` property of [BDKCallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [BDKCallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
    <img src="img/ui_customization_text_editor.png" />
</p>

### Chat

To brand the [ChannelViewController][channel_view_controller_doc_ref] you have to set the `theme` property of [ChannelViewControllerConfiguration][channel_view_controller_configuration_doc_ref] and give the configuration to the view controller instance before the view is loaded.

<p align="center">
    <img src="img/ui_customization_chat.png" />
</p>
    
### In-app notifications

To customize the in-app notification view, you can override the desired BDKTheme properties of the [BDKInAppNotificationsCoordinator][in_app_notification_coordinator_doc_red] `theme` istance, tipically inside your `AppDelegate` implementation:

```objective-c
@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{   
	//This will set the desired font to all Bandyer in-app notification title labels.
    BandyerSDK.instance.notificationsCoordinator.theme.emphasisFont = [UIFont systemFontOfSize:20 weight:UIFontWeightHeavy];
    return YES;
}

@end
```

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
	    //This will set the desired font to all Bandyer in-app notification title labels.
        BandyerSDK.instance().notificationsCoordinator?.theme?.emphasisFont = UIFont.systemFont(ofSize: 20, weight: .heavy)
        return true
    }
}
```
<p align="center">
    <img src="img/ui_customization_notification.png" />
</p>

## Dark mode

Starting from iOS 13, Apple introduces [Dark Appearance][dark_mode_apple_guide]. We support it as well, let you set the BDKTheme colors properties and allocate them using the OS [dynamicProvider][ui_color_init_apple_doc_ref] initalizer.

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

> **Remark** The Call view controller has a fixed dark appearance.

#### File sharing

<p align="center">
   <img src="img/ui_customization_empty_upload_appearance.png" />
 	<em align="center">Upload controller without items</em>
</p>
 
<p align="center">
   <img src="img/ui_customization_empty_download_appearance.png" />
	<em align="center">Download controller without items</em>
</p>
 
<p align="center">
	<img src="img/ui_customization_item_upload_appearance.png" />
	<em align="center">Upload controller with an item</em>
</p>
 
<p align="center">
  	<img src="img/ui_customization_item_download_appearance.png" />
	<em align="center">Download controller with an item</em>
</p>

#### Whiteboard

<p align="center">
    <img src="img/ui_customization_whiteboard_appearance.png" />
	 <em align="center">Whiteboard on success loading</em>
</p>
 
<p align="center">
    <img src="img/ui_customization_whiteboard_reload_appearance.png" />
	 <em align="center">Whiteboard on error loading</em>
</p>	 

<p align="center">
    <img src="img/ui_customization_text_editor_appearance.png" />
	 <em align="center">Whiteboard text editor light and dark appearance</em>    
</p>

#### Chat

<p align="center">
    <img src="img/ui_customization_chat_appearance.png" />
</p>

#### In-app notifications

<p align="center">
    <img src="img/ui_customization_in_app_notification_appearance.png" />
</p>
    
## What's next

- [Customizing user information][customizing-user-info-guide] 
- [Custom formatters][custom_formatters] 

[theme_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKTheme.html
[call_view_controller_configuration_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewControllerConfiguration.html
[channel_view_controller_configuration_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewControllerConfiguration.html
[call_view_controller_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/BDKCallViewController.html
[call_window_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/CallWindow.html
[channel_view_controller_doc_ref]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Classes/ChannelViewController.html
[dark_mode_apple_guide]: https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/dark-mode
[ui_color_init_apple_doc_ref]: https://developer.apple.com/documentation/uikit/uicolor/3238041-init
[in_app_notification_coordinator_doc_red]: https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/latest/Protocols/BDKInAppNotificationsCoordinator.html
[customizing-user-info-guide]: https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Customizing-user-information
[custom_formatters]:
https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Custom-formatters
