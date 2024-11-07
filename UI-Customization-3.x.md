This guide will show you how to customize the Bandyer UI using the BandyerSDK 2.0 version. If you are targeting a 1.x version you should take a look at this [guide](ui-customization-guide-1.x) instead.

# Table of contents:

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

BandyerSDK allows you to change several UI properties to customize our UI as needed. The [Theme][theme_doc_ref] object exsposes several properties that enables you to apply all the possible customization.

| Property name              | Description                                                         |
|----------------------------|---------------------------------------------------------------------|
| `primaryBackgroundColor`   | Background color used for any root view                             |
| `secondaryBackgroundColor` | Background color used for any supplementary views inside a view     |
| `tertiaryBackgroundColor`  | Background color used for any views that will have less visual importance than the views coloured with the secondary background color  |
| `accentColor`              | The tint color for any views                                        |
| `keyboardAppearance`       | The keyboard appearance used for any text views                     |
| `barTranslucent`           | Translucent property applied to any bars                            |
| `barStyle`                 | The bar style property applied to any bars                          |
| `barTintColor`             | The tint color applied to any bars                                  |
| `navBarTitleFont`          | The font attribute applied to any navigation bar titles             |
| `barItemFont`              | The font attribute applied to any tab bar items                     |
| `bodyFont`                 | The font applied to any textual views                               |
| `font`                     | The font applied to all standard labels                             |
| `emphasisFont`             | The font applied to all labels that require emphasis                |
| `secondaryFont`            | The font applied to all secondary labels                            |
| `mediumFontPointSize`      | The font applied to all medium labels                               |
| `largeFontPointSize`       | The font applied to all large labels                                |

In this guide you will find several illustration, listing all [Theme][theme_doc_ref] properties with their corresponding UI elements.

## Usage

To customize our UI there are two options:

- **Override the required properties of the BDKTheme default instance**
- **Initialize an instance of BDKTheme class and use it to configure the Bandyer view controllers**

The first option will set the global properties of the [Theme][theme_doc_ref] class, which will apply the given values to all the Bandyer view controllers and the corresponding UI components will change. For example, you can do it inside your `AppDelegate` implementation:

<details>

<summary>Swift example</summary>

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        //This will set the main view background color as systemYellow color in all Bandyer view controllers.       
        Theme.default().primaryBackgroundColor = .systemYellow
        return true
    }
}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{   
    //This will set the main view background color as systemYellow color in all Bandyer view controllers.
    BDKTheme.defaultTheme.primaryBackgroundColor = UIColor.systemYellowColor;
    return YES;
}

@end
```

</details>

With the second option it is only possible to change the UI for a particular view controller. Each view controller configuration object ([CallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and [ChannelViewControllerConfiguration][channel_view_controller_configuration_doc_ref]) provides at least one theme property. Setting this property will apply the UI customization. 

The next sections will show you the mapping between theme properties and UI elements for each Bandyer view controller.

### Call

To customize the CallViewController you have to set the `callTheme` property of [CallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [CallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
   <img src="img/3/theme/ui_customization_call_nav_bars.png" />
	<em align="center">Different navigation bar scenarios during a call</em>
</p>
    
<p align="center">
    <img src="img/3/theme/ui_customization_call_user_placeholder.png" />
	 <em align="center">User placeholder during audio only call</em>
</p>
 
 <p align="center">
    <img src="img/3/theme/ui_customization_call_preview_unavailable.png" />
	 <em align="center">Device camera not available</em>
 </p>
 
<p align="center">
	 <img src="img/3/theme/ui_customization_call_reconnecting.png" />
	 <em align="center">Reconnection in progress</em>
</p>	 
	 

### File sharing

To customize the File sharing view controller you have to set the `fileSharingTheme` property of [CallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [CallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

 <p align="center">
    <img src="img/3/theme/ui_customization_file_share_empty_pages.png" />
 	 <em align="center">Upload / Download controller without items</em>
 </p>
 
 <p align="center">
    <img src="img/3/theme/ui_customization_file_share_pages_with_elements.png" />
 	 <em align="center">Upload / Download controller with an item</em>
 </p>
 

### Whiteboard

To customize the Whiteboard view controller you have to set the `whiteboardTheme` property of [CallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [CallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
    <img src="img/3/theme/ui_customization_whiteboard.png" />
</p>

#### Text editor

To customize the whiteboard Text editor view controller you have to set the `whiteboardTextEditorTheme` property of [CallViewControllerConfiguration][call_view_controller_configuration_doc_ref] and give the configuration to the [CallViewController][call_view_controller_doc_ref] or [CallWindow][call_window_doc_ref] instances before the view is loaded.

<p align="center">
    <img src="img/3/theme/ui_customization_text_editor.png" />
</p>

### Chat

To customize the [ChannelViewController][channel_view_controller_doc_ref] you have to set the `theme` property of [ChannelViewControllerConfiguration][channel_view_controller_configuration_doc_ref] and give the configuration to the view controller instance before the view is loaded.

<p align="center">
    <img src="img/3/theme/ui_customization_chat.png" />
</p>
    
### In-app notifications

To customize the in-app notification view, you can override the BDKTheme properties of the [InAppNotificationsCoordinator][in_app_notification_coordinator_doc_red] `theme` instance, for example inside your `AppDelegate` implementation:

<details>

<summary>Swift example</summary>

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    //This will set the choosen font to all Bandyer in-app notification title labels.
        BandyerSDK.instance().notificationsCoordinator?.theme?.emphasisFont = UIFont.systemFont(ofSize: 20, weight: .heavy)
        return true
    }
}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{   
    //This will set the chosen font to all Bandyer in-app notification title labels.
    BandyerSDK.instance.notificationsCoordinator.theme.emphasisFont = [UIFont systemFontOfSize:20 weight:UIFontWeightHeavy];
    return YES;
}

@end
```

</details>

<p align="center">
    <img src="img/3/theme/ui_customization_notification.png" />
</p>

## Dark mode

Starting from iOS 13, Apple introduced [Dark Appearance][dark_mode_apple_guide]. The BandyerSDK supports it as well. In order for you to create a dynamic color that changes based on the system appearance, you should provide a color for the [Theme][theme_doc_ref] properties you want to customise using the [UIColor dynamicProvider][ui_color_init_apple_doc_ref] initializer.

The following code snippets show you an example of how you can create a UIColor instance that changes dinamically based on the current user interface style.

<details>

<summary>Swift example</summary>

```swift
let dynamicColor = UIColor { traitCollection -> UIColor in
    switch traitCollection.userInterfaceStyle {
        case .dark:
            return .blue
        default:
            return .red
     }
 }
            
Theme.default().accentColor = dynamicColor
```

</details>

<details>

<summary>Objective-c example</summary>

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

</details>

In the examples above the theme accentColor will be blue when the system is in dark mode and red when the system is in light mode.

The following screenshots show you the different appearance of all Bandyer view controllers in both Light and Dark mode.

> **Remark** The CallViewController has a fixed dark appearance.

#### File sharing

<p align="center">
   <img src="img/3/theme/ui_customization_empty_upload_appearance.png" />
 	<em align="center">Upload controller without items</em>
</p>
 
<p align="center">
   <img src="img/3/theme/ui_customization_empty_download_appearance.png" />
	<em align="center">Download controller without items</em>
</p>
 
<p align="center">
	<img src="img/3/theme/ui_customization_item_upload_appearance.png" />
	<em align="center">Upload controller with an item</em>
</p>
 
<p align="center">
  	<img src="img/3/theme/ui_customization_item_download_appearance.png" />
	<em align="center">Download controller with an item</em>
</p>

#### Whiteboard

<p align="center">
    <img src="img/3/theme/ui_customization_whiteboard_appearance.png" />
	 <em align="center">Whiteboard on success loading</em>
</p>
 
<p align="center">
    <img src="img/3/theme/ui_customization_whiteboard_reload_appearance.png" />
	 <em align="center">Whiteboard on error loading</em>
</p>	 

<p align="center">
    <img src="img/3/theme/ui_customization_text_editor_appearance.png" />
	 <em align="center">Whiteboard text editor</em>    
</p>

#### Chat

<p align="center">
    <img src="img/3/theme/ui_customization_chat_appearance.png" />
</p>

#### In-app notifications

<p align="center">
    <img src="img/3/theme/ui_customization_in_app_notification_appearance.png" />
</p>
    
## What's next

- [Customizing user information][customizing-user-info-guide] 
- [Custom formatters][custom_formatters] 

[theme_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BDKTheme.html
[call_view_controller_configuration_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BDKCallViewControllerConfiguration.html
[channel_view_controller_configuration_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewControllerConfiguration.html
[call_view_controller_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BDKCallViewController.html
[call_window_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/CallWindow.html
[channel_view_controller_doc_ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/ChannelViewController.html
[dark_mode_apple_guide]: https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/dark-mode
[ui_color_init_apple_doc_ref]: https://developer.apple.com/documentation/uikit/uicolor/3238041-init
[in_app_notification_coordinator_doc_red]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/BDKInAppNotificationsCoordinator.html
[customizing-user-info-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information-3.x
[custom_formatters]:
https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Custom-formatters
[ui-customization-guide-1.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/UI-Customization-1.x