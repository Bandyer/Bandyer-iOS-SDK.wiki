Starting from 4.2.0 version, the SDK allows host applications to change which buttons will appear in the call UI during a call.

# Table of contents

- [Overview](#overview)
- [Buttons provider](#buttons-provider)
- [Custom buttons](#custom-buttons)
- [Buttons layout](#buttons-layout)

# Overview

The Kaleyra video SDK now allows host app to decide which buttons should appear in the call interface. This allows you to add, remove or change the order of the buttons in the call bottom sheet. This feature will also allow you to add custom buttons to the bottom sheet appearing alongside with SDK supplied buttons.
This is an opt-in feature, if you opt-out for this feature the SDK will present the required buttons needed to support a voice or a video call, as it did in previous versions.

# Buttons provider

The [buttons provider][buttons-provider-doc] is a custom supplied function provided to the [CallViewController][callviewcontroller-doc] object handling the user interface for a call. This function is the customisation point your app can use to change or update the buttons presented by the [CallViewController][callviewcontroller-doc]. This function will be invoked by the SDK whenever it is about to display the call control buttons on screen, providing an array containing all the default [CallButton][call-button-doc] it will display for the current call. Your implementation may change the provided array, adding or removing buttons or it may also reorder the provided array, or it may also disregard the provided list providing a different one altogether. Below you'll find several examples showing you how to use this feature in your app:

## Adding buttons

Let's pretend you want to add the "file share" button regardless of whether the tool is available or not. Then in your implementation, you'd do as follows:

```swift
import UIKit
import KaleyraVideoSDK

class MyViewController: UIViewController {

    lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)
  
    private func present(call: Call) {
        let controller = CallViewController(call: call, configuration: .init())
        controller.delegate = self
        controller.buttonsProvider = { defaults in
        	var buttons = defaults
        	if !buttons.contains(.fileShare) {
        		buttons.append(.fileShare)
        	}
        	return buttons
        }
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}
```

Here's an image representation showing you how adding the file share button to the default button list provided for a voice call would look like on screen:

<table>
<tr>
<th> Default </th>
<th> Customized </th>
</tr>
<tr>
<td>

![Default buttons](img/4/call-buttons/voice-default.png)

</td>
<td>

![Customized buttons adding file share button](img/4/call-buttons/voice-file-share.png)

</td>
</tr>
</table>

## Removing buttons

Let's now pretend you want to remove the microphone from the list of buttons presented to the user in a call:

```swift
import UIKit
import KaleyraVideoSDK

class MyViewController: UIViewController {

    lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)
  
    private func present(call: Call) {
        let controller = CallViewController(call: call, configuration: .init())
        controller.delegate = self
        controller.buttonsProvider = { defaults in
        	var buttons = defaults
        	buttons.removeAll(where: { $0 == .microphone })
        	return buttons
        }
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}
```

# Custom buttons

The Kaleyra Video SDK allows you to add custom buttons to the call controls interface. Here's an example:

```swift
import UIKit
import KaleyraVideoSDK

class MyViewController: UIViewController {

    lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)
  
    private func present(call: Call) {
        let controller = CallViewController(call: call, configuration: .init())
        controller.delegate = self
        controller.buttonsProvider = { defaults in
            var buttons = defaults
            buttons.append(.custom(config: .init(text: "map", icon: UIImage(systemName: "map")!, action: {
                debugPrint("Touched!")
            })))
            return buttons
        }
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}
```

When you add a custom button you are required to provide a string representing the button's title and the button's icon. If you keep a reference to the [Config][call-button-config-doc] object provided to the [CallButton][call-button-doc] custom value, and you change one of its properties, those changes will be reflected immediately on screen.

# Buttons layout

The SDK will layout the buttons grouping them into two sections, the "main" section, the one containing the buttons always visible during a call, is placed at the bottom of the screen, the second section will contain all other buttons. These buttons will appear when the user expands the bottom sheet, otherwise they will be concealed during the call. Each section is divided into rows containing the maximum number of items fitting into the available space reserved for the call controls view. When laying out the buttons provided by the buttons provider, the SDK will put the first items contained in the returned array into the main section as well as the next items until the maximum number of fitting items is reached, then if this limit is exceeded the remaining items will be put into the secondary section filling the section starting from the top left corner.
Let's pretend you're buttons provider implementation returns an array containing 11 buttons:


```swift
import UIKit
import KaleyraVideoSDK

class MyViewController: UIViewController {

    lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)
  
    private func present(call: Call) {
        let controller = CallViewController(call: call, configuration: .init())
        controller.delegate = self
        controller.buttonsProvider = { _ in
            [.hangUp, .microphone, .camera, .flipCamera, .cameraEffects, .audioOutput, .fileShare, .screenShare(onTap: .askUser), .chat, .whiteboard, .custom(config: .init(text: "map", icon: UIImage(systemName: "map")!, action: {}))]
        }
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}
```

Then the SDK will try to fit as many buttons as it can in the main section of the bottom sheet, moving the ones that don't fit inside that section in the "concealed" section:

![Layout example](img/4/call-buttons/layout-example.png)

As you can see from the image above the "main" section of the call controls is filled with the first 4 buttons found in the array returned by the buttonsProvider. The remaining buttons appear in the "concealed" section displayed left to right from top to bottom.

## Sorting Buttons

Starting from version 4.5.0, the Kaleyra Video iOS SDK provides the ability to sort call buttons using a SortComparator provided by the SDK.

### Overview

By using the CallButtonSortComparator supplied by the SDK, you can easily sort the call buttons according to what we have identified as the most effective and intuitive layout during a call. This helps improve the user experience by ensuring that the most relevant actions are more accessible.

The comparator can be applied to any sequence of call buttons (e.g., an array) to achieve the recommended order.

An instance of this comparator can be created using the static property named 'default'.

### Example Usage

```swift
var buttons: [CallButton] = [.hangUp, .camera, .microphone, .settings]
buttons.sort(using: .default)
```

[callviewcontroller-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.2.0/documentation/kaleyravideosdk/callviewcontroller
[buttons-provider-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.2.0/documentation/kaleyravideosdk/callviewcontroller/buttonsprovider
[call-button-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.2.0/documentation/kaleyravideosdk/callbutton
[call-button-config-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.2.0/documentation/kaleyravideosdk/callbutton/config