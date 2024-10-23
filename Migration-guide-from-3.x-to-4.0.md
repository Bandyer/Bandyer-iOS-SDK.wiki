This guide will introduce you to the changes made to the KaleyraVideo SDK 4.0 version. 

# Table of contents
- [Requirements](requirements)
  - [Minimum deployment target](#minimum-deployment-target)
  - [Objective-c support](#objective--c-support)
- [Upgrading the package](upgrading-the-package)
- [Migrating to 4.0](#migrating-to-4-0)
  - [Framework name](#framework-name)

## Requirements

### Minimum deployment target

The **Kaleyra Video SDK** changed its deployment target from iOS 12.0 to iOS 15.0.

### Objective-c support

The 4.0 version drops support to objective-c. The framework is completely written in swift, it provides public APIs for swift only. If your application is written in objective-c you'd need to write swift code in order to interface with the KaleyraVideo SDK.

## Upgrading the package

This section will guide you through upgrading the package version. We provide guides for both [SPM](spm) and [Cocoapods](cocoapods), please follow the guide for the package manager of your choice.

### SPM

The github repository has moved from https://github.com/Bandyer/Bandyer-iOS-SDK to https://github.com/KaleyraVideo/VideoiOSSDK, you shouldn't change the package url, but in case this should be needed you can change the package URL from the Xcode interface.
Open your application project in Xcode, select the project file and in the editor panel select the project name (above the application targets). Then, once the project settings have been selected, click on the "Package Dependencies" tab, remove the "Bandyer" dependency then add a new dependency clicking on the "+" icon. In the panel that opened add the https://github.com/KaleyraVideo/VideoiOSSDK URL in the search field, then select the dependency rule of your preference and click "Add Package".

### Cocoapods

In your application's Podfile, change the pod name from **Bandyer** to **KaleyraVideoSDK** and update the platform version to 15.0. 


<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```ruby
use_frameworks!

target 'MyApp' do
  platform :ios, '10.0'

  pod 'Bandyer'
end

```

</td>
<td>

```ruby
use_frameworks!

target 'MyApp' do
  platform :ios, '15.0'

  pod 'KaleyraVideoSDK', '~> 4.0'
end
```

</td>
</tr>
</table>

## Migrating to 4.0

The KaleyraVideo framework has been renamed from "Bandyer" to "KaleyraVideoSDK". This means you must change all files importing the KaleyraVideoSDK framework replacing all the occurrences of "import Bandyer" like so:

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
import Foundation
import UIKit
import Bandyer
```

</td>
<td>

```swift
import Foundation
import UIKit
import KaleyraVideoSDK
```

</td>
</tr>
</table>


### SDK configuration

The [Config][Config] value has been simplified changing its semantic from a reference type to a value type. It can now be created and modified as needed before providing it to the SDK. 
Call tools configuration has been moved, it is now possible to change the tools settings without reconfiguring the SDK (more on this later...).

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
let config = try ConfigBuilder(appID: "My app id", environment: .sandbox, region: .europe)
                        .callKit { callkit in
                            callkit.enabled { provider in
                                provider
                                    .supportedHandles([.generic])
                                    .ringtoneSound("MyRingtoneSound")
                                    .icon(UIImage(named: "callkit-icon")!)
                            }
                        }
                        .voip { voip in
                            voip.automatic(pushRegistryDelegate: self)
                        }
                        .tools { tools in
                            tools.chat()
                                 .whiteboard(uploadEnabled: true)
                                 .fileshare()
                        }
                        .build()
                
BandyerSDK.instance.configure(config)
```

</td>
<td>

```swift
var config = Config(appID: "My app id", region: .europe, environment: .sandbox)
config.callKit = .enabled(.init(icon: UIImage(named: "callkit-icon")))
config.voip = .automatic(listenForNotificationsInForeground: false)

do {
    try KaleyraVideo.instance.configure(config)
} catch {
    print("Could not configure the SDK because of \(error)")
}
```

</td>
</tr>
</table>

### VoIP notifications

The SDK now handles VoIP notifications immediately once configured, even before the connect method has been called. We also changed how the push token is provided to the host app.
If you let the SDK handle VoIP notifications automatically for you, you can get the device VoIP push token at any time subscribing to the [Conference][Conference] `voipCredentialsPublisher` property.

```swift
var config = Config(appID: "APP ID", region: .europe, environment: .sandbox)
config.voip = .automatic(listenForNotificationsInForeground: false)

do {
    try KaleyraVideo.instance.configure(config)
    KaleyraVideo.instance.conference?.voipCredentialsPublisher.sink { credentials in
        print("Token: \(credentials?.tokenAsString)")
    }.store(in: &subscriptions)
} catch {}
```

### Connect / disconnect

The connect and disconnect methods have changed in the 4.0 version removing the Session object. The SDK provides an async and a sync variants for both connect and disconnect methods. 

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
func connect() {
    BandyerSDK.instance.callClient.add(observer: self, queue: .main)
    BandyerSDK.instance.chatClient.add(observer: self, queue: .main)

    let provider = MyAccessTokenProvider()
    let session = Session(userId: "alice", tokenProvider: provider)
    BandyerSDK.instance.connect(session)
}

func disconnect() {
    BandyerSDK.instance.disconnect()
}

extension MyClass: CallClientObserver {

    func callClientDidChangeState(_ client: CallClient, oldState: CallClientState, newState: CallClientState) {
        debugPrint("Client did change state")
    }

    func callClientWillChangeState(_ client: CallClient, oldState: CallClientState, newState: CallClientState) {
        debugPrint("Client will change state")
    }
}

extension MyClass: ChatClientObserver {

    func chatClientDidChangeState(_ client: ChatClient, oldState: ChatClientState, newState: ChatClientState) {
        debugPrint("Client did change state")
    }

    func chatClientWillChangeState(_ client: ChatClient, oldState: ChatClientState, newState: ChatClientState) {
        debugPrint("Client will change state")
    }
}
```

</td>
<td>

```swift
func connect() {
    KaleyraVideo.instance.conference?.statePublisher.receive(on: DispatchQueue.main).sink { newState in
        debugPrint("Conference state changed to \(newState)")
    }.store(in: &subscriptions)
    KaleyraVideo.instance.conversation?.statePublisher.receive(on: DispatchQueue.main).sink { newState in
        debugPrint("Conversation state changed to \(newState)")
    }.store(in: &subscriptions)
    
    do {
        try KaleyraVideo.instance.connect(userId: "alice", provider: MyAccessTokenProvider()) 
    } catch {
        debugPrint("Could not connect the video sdk because of \(error)")
    }
}

func disconnect() {
    KaleyraVideo.instance.disconnect()
}
```

</td>
</tr>
</table>

### Tools

### Voice prompts

Voice prompts can now be inhibited at any time (they are enabled by default) changing the `voicePrompts` property on the SDK singleton.

```swift
KaleyraVideo.instance.voicePrompts = .disabled
```

### User Details

[UserDetails][UserDetails] now have three properties representing user's display information:

- **displayName**: the name displayed by the SDK when referring to the user
- **imageURL**: the URL of the user's profile image
- **handle**: The CallKit handle representing the user in the system call UI.

The [UserDetailsProvider][UserDetailsProvider] protocol has changed as well, it now requires only one method to be implemented.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
func provideDetails(_ userIds: [String], completion: @escaping ([UserDetails]) -> Void) {
    completion(userIds.map {
        let contact = findContact(userID: $0)

        return UserDetails(userID: $0,
                           firstname: contact?.firstName,
                           lastname: contact?.lastName,
                           email: contact?.email,
                           imageURL: contact?.profileImageURL)
    })
}
    
func provideHandle(_ userIds: [String], completion: @escaping (CXHandle) -> Void) {
    let names = userIds.map({ findContact(userID: $0)?.fullName ?? $0 })
    let handle = CXHandle(type: .generic, value: names.joined(separator: ", "))
    completion(handle)
}
```

</td>
<td>

```swift
func provideDetails(_ userIds: [String], completion: @escaping (Result<[UserDetails], Error>) -> Void) {
    completion(.success(userIds.map {
        let contact = findContact(userID: $0)
        return .init(userID: $0, displayName: contact?.fullName, imageURL: contact?.profileImageURL, handle: contact?.fullName.map { .init(type: .generic, value: $0) })
    }))
}
```

</td>
</tr>
</table>

### In-app Notifications

The old **InAppNotificationsCoordinator** has been renamed to [InAppNotifications][InAppNotifications]. We also changed its interface removing the "fileShareListener" and renaming the "chatListener" property to "delegate". The **InAppChatNotificationTouchListener** has been renamed to [InAppNotificationsDelegate][InAppNotificationsDelegate], however its interface didn't change.
The [InAppNotifications][InAppNotifications] object has been moved from the singleton instance to the [Conversation][Conversation] object. In-app notifications will be presented for chat messages only if this service is started

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
class MyClass {
    func startInAppNotifications() {
        BandyerSDK.instance.notificationsCoordinator?.chatListener = self
        BandyerSDK.instance.notificationsCoordinator?.fileShareListener = self
        BandyerSDK.instance.notificationsCoordinator?.start()
    }

    func stopInAppNotifications() {
        BandyerSDK.instance.notificationsCoordinator?.stop()
    }
}

extension MyClass: InAppChatNotificationTouchListener {
    
    func onTouch(_ notification: ChatNotification) {
        debugPrint("Do something")
    }
}

extension MyClass: InAppFileShareNotificationTouchListener {

    func onTouch(_ notification: FileShareNotification) {
        debugPrint("Do something")
    }
}
```

</td>
<td>

```swift
class MyClass {
    func startInAppNotifications() {
        KaleyraVideo.instance.conversation?.notifications.delegate = self
        KaleyraVideo.instance.conversation?.notifications.start()
    }

    func stopInAppNotifications() {
        KaleyraVideo.instance.conversation?.notifications.stop()
    }
}

extension MyClass: InAppNotificationsDelegate {
    
    func onTouch(_ notification: ChatNotification) {
        debugPrint("Do something")
    }
}

```

</td>
</tr>
</table>

[Config]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/config
[Conference]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conference
[Conversation]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conversation
[UserDetails]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetails
[UserDetailsProvider]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetailsprovider
[InAppNotifications]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotifications
[InAppNotificationsDelegate]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotificationsdelegate

