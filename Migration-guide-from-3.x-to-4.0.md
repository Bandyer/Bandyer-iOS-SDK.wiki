This guide will introduce you to the changes made to the KaleyraVideo SDK 4.0 version. 

# Table of contents
- [Requirements](#requirements)
  - [Minimum deployment target](#minimum-deployment-target)
  - [Objective-c support](#objective-c-support)
- [What's new](#what-s-new)
- [Upgrading the package](#upgrading-the-package)
  - [SPM](#spm)
  - [Cocoapods](#cocoapods)
- [Migrating to 4.0](#migrating-to-40)
  - [Configuration](#configuration)
  - [VoIP notifications](#voip-notifications)
  - [Connect / disconnect](#connect--disconnect)
  - [Calls](#calls)
    - [Creating calls](#creating-calls)
    - [Presenting the Call UI](#presenting-the-call-ui)
    - [Incoming calls](#incoming-calls)
    - [Tools](#tools)
    - [Camera position](#camera-position)
  - [Conversation](#conversation)    
  - [Voice prompts](#voice-prompts)
  - [User Details](#user-details)
  - [In-app notifications](#in-app-notifications)
  - [UI customization](#ui-customization)

## Requirements

### Minimum deployment target

The **Kaleyra Video SDK** changed its deployment target from iOS 12.0 to iOS 15.0.

### Objective-c support

The 4.0 version drops support to objective-c. The framework is completely written in swift, it provides public APIs for swift only. If your application is written in objective-c you'd need to write swift code in order to interface with the KaleyraVideo SDK.

## What's new

- UI/UX: The user interface has been completely re-designed creating a consistent interface for all the three major supported platforms
- Accessibility: The user interface has now support for Accessibility
- Programmatic calls: Calls can now be started and ended at runtime using code using the SDK APIs
- Uniform APIs between mobile clients
- Custom UI appearance, server or client driven.
- VoIP notifications management has been simplified 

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


### Configuration

The [Config][Config] value has been simplified changing its semantic from a reference type to a value type. It can now be created and modified as needed before providing it to the SDK. 
Call tools configuration has been moved, it is now possible to change the tools settings without reconfiguring the SDK (more on this [later](#tools)...).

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

### Calls

Calls can now be created programmatically using one of the methods provided by the [Conference][Conference] object. The [Conference][Conference] object is immediately available after the SDK has been configured and its state can be observed subscribing to its **statePublisher** property. 

#### Creating calls

Starting from version 4 the creation of a call and its presentation have been decoupled.
Let's pretend you want to create an outgoing call: in the SDK version 3 you had to create the call user interface and then ask it to handle an intent, now in the version 4 you must invoke the "call" method on the [Conference][Conference] object, the same is true for URL based calls.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
let window = CallWindow()
window.delegate = self

func startOutgoingCall() {
    let intent = StartOutgoingCallIntent(callees: ["alice", "bob"], options: .init(callType: .audioOnly, recordingType: .none, duration: 0))
    window.presentCallViewController(for: intent) { error in }    
}

func joinCall(from url: URL) {
    let intent = JoinURLIntent(url: url)
    window.presentCallViewController(for: intent) { error in }    
}

```

</td>
<td>

```swift
func startOutgoingCall() {
    KaleyraVideo.instance.conference?.call(callees: ["alice", "bob"], options: .init(type: .audioOnly)) { result in }
}

func joinCall(from url: URL) {
    KaleyraVideo.instance.conference?.join(url: url) { result in }
}

```

</td>
</tr>
</table>

#### Presenting the Call UI

The [CallViewController][CallViewController] and the [CallWindow][CallWindow] public interfaces have changed and they have been simplified a lot. Let's pretend you want to start a video call with "Alice", and you want to present the user interface of the call. Below you'll find the comparison between how you would have do it with the version 3 and how you would do it with the version 4.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
class MyViewController: UIViewController {

    private lazy var callWindow: CallWindow = {
        var window: CallWindow
        if CallWindow.instance != nil {
            window = CallWindow.instance!
        } else {
            window = CallWindow()
        }

        window.callDelegate = self
        return window
    }()
    
    func startOutgoingCall(callees: [String]) {
        let config = CallViewControllerConfigurationBuilder()
            .withCallInfoTitleFormatter(ContactInfoFormatter())
            .withFeedbackEnabled()
            .build()
        
        callWindow.setConfiguration(config)
            
        let intent = StartOutgoingCallIntent(callees: ["alice"], options: .init(callType: .audioVideo))

        callWindow.presentCallViewController(for: intent) { error in
            guard let error = error else { return }
                
            debugPrint("An error occurred while presenting the call interface \(error)")
        }
    }
}

extension MyViewController: CallWindowDelegate {

    func callWindowDidFinish(_ window: CallWindow) {
        window.isHidden = true
    }

    func callWindow(_ window: CallWindow, openChatWith intent: OpenChatIntent) {
        print("Open chat with intent \(intent)")
    }
}
```

</td>
<td>

```swift
class MyViewController: UIViewController {

    private lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)

    override func viewDidLoad() {
        super.viewDidLoad()

        KaleyraVideo.instance.conference?.callPublisher.compactMap({ $0 }).receive(on: DispatchQueue.main).sink { [weak self] call in
            self?.presentCall(call)
        }.store(in: &subscriptions)
    }
    
    func startOutgoingCall(callees: [String]) {
        KaleyraVideo.instance.conference?.call(callees: ["alice"], options: .init()) { result in 
            debugPrint("Call dial result \(result)")
        }
    }

    func presentCall(_ call: Call) {
        let controller = CallViewController(call: call, configuration: .init(feedback: .init()))
        controller.delegate = self
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}

extension MyViewController: CallViewControllerDelegate {

    func callViewControllerDidFinish(_ controller: CallViewController) {
        callWindow.set(rootViewController: nil, animated: true) { _ in
            self.callWindow.isHidden = true
        }
    }
}

```

</td>
</tr>
</table>

#### Incoming calls

In version 3, incoming calls where handled differently from outgoing calls. In version 4, we uniformed how incoming calls should be handled by the host app. 
Let's pretend you want your app to handle both incoming calls (regardless from where they are originated) and outgoing calls.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
class MyViewController: UIViewController {

    private lazy var callWindow: CallWindow = {
        var window: CallWindow
        if CallWindow.instance != nil {
            window = CallWindow.instance!
        } else {
            window = CallWindow()
        }

        window.callDelegate = self
        return window
    }()
    
    override func viewDidLoad() {
        super.viewDidLoad()
    
        BandyerSDK.instance.callClient.addIncomingCall(observer: self, queue: .main)
    }
    
    func startOutgoingCall(callees: [String]) {
        presentCall(StartOutgoingCallIntent(callees: callees, options: .init(callType: .audioVideo)))
    }

    fileprivate func presentCall(_ intent: Intent) {
        let config = CallViewControllerConfigurationBuilder()
            .withCallInfoTitleFormatter(ContactInfoFormatter())
            .withFeedbackEnabled()
            .build()
        
        callWindow.setConfiguration(config)
        callWindow.presentCallViewController(for: intent) { error in
            guard let error = error else { return }
        
            debugPrint("An error occurred while presenting the call interface \(error)")    
        }
    }
}

extension MyViewController: IncomingCallObserver {
    
    func callClient(_ client: CallClient, didReceiveIncomingCall call: Call) {
        presentCall(HandleIncomingCallIntent(call: call))
    }
}

extension MyViewController: CallWindowDelegate {

    func callWindowDidFinish(_ window: CallWindow) {
        window.isHidden = true
    }

    func callWindow(_ window: CallWindow, openChatWith intent: OpenChatIntent) {
        print("Open chat with intent \(intent)")
    }
}

```

</td>
<td>

```swift
class MyViewController: UIViewController {

    private lazy var callWindow: CallWindow = .init(windowScene: view.window!.windowScene!)

    override func viewDidLoad() {
        super.viewDidLoad()

        KaleyraVideo.instance.conference?.callPublisher.compactMap({ $0 }).receive(on: DispatchQueue.main).sink { [weak self] call in
            self?.presentCall(call)
        }.store(in: &subscriptions)
    } 
    
    func startOutgoingCall(callees: [String]) {
        KaleyraVideo.instance.conference?.call(callees: callees, options: .init()) { result in 
            debugPrint("Call dial result \(result)")
        }
    }

    private func presentCall(_ call: Call) {
        let controller = CallViewController(call: call, configuration: .init(feedback: .init()))
        controller.delegate = self
        callWindow.makeKeyAndVisible()
        callWindow.set(rootViewController: controller, animated: true)
    }
}

extension MyViewController: CallViewControllerDelegate {

    func callViewControllerDidFinish(_ controller: CallViewController) {
        callWindow.set(rootViewController: nil, animated: true) { _ in
            self.callWindow.isHidden = true
        }
    }
}
```

</td>
</tr>
</table>

> [!NOTE]
> Notice how the version 4 is identical to the one in the [Presenting the call UI](#presenting-the-call-ui) section. 

#### Tools

Tools configuration has been moved from the [Config][Config] object to the [ConferenceSettings][ConferenceSettings] object. Now you can change the tools the SDK will use in a call by changing the **settings** property on the [Conference][Conference] object. These settings can be changed at runtime in order to change the toolset available during any call.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
let builder = ConfigBuilder(appID: "app id", environment: .sandbox, region: .europe)
builder.tools = { tools in
    tools.inAppScreenSharing()
    tools.fileshare()
    tools.broadcastScreenSharing(appGroupIdentifier: "group.com.acme.myapp", broadcastExtensionBundleIdentifier: "com.acme.myapp")
}

BandyerSDK.instance.configure(try! builder.build())
```

</td>
<td>

```swift
// After the SDK has been configured
KaleyraVideo.instance.conference?.settings.tools.inAppScreenSharing = .enabled
KaleyraVideo.instance.conference?.settings.tools.fileshare = .enabled
KaleyraVideo.instance.conference?.settings.tools.broadcastScreenSharing = .enabled(appGroupIdentifier: try! .init("group.com.acme.myapp"), extensionBundleIdentifier: "com.acme.myapp")
```

</td>
</tr>
</table>

#### Camera position

Like the tools, the camera position setting has been moved to the [ConferenceSettings][ConferenceSettings] object as well. Now you can change the starting camera position in a video call by changing the "camera" property on the "settings" property of the Conference object.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
let builder = ConfigBuilder(appID: "app id", environment: .sandbox, region: .europe)
builder.camera { camera in
    camera.withCameraPosition(.back)
}

BandyerSDK.instance.configure(try! builder.build())
```

</td>
<td>

```swift
// After the SDK has been configured

KaleyraVideo.instance.conference?.settings.camera = .back
```

</td>
</tr>
</table>

#### Conversation

The ChatClient is now represented by the [Conversation][Conversation] object. At the moment of this writing, the SDK does not expose APIs for creating Chats programmatically. However, you can still open a chat with another user using the [ChatViewController][ChatViewController]
Let's pretend you want to present the UI for a chat between the current user and "Alice".

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
class MyViewController: UIViewController {

    func openChat(with user: String) {
        let intent = OpenChatIntent.openChat(with: user)
        let configuration = ChannelViewControllerConfiguration(audioButton: true, videoButton: true)

        let controller = ChannelViewController()
        controller.configuration = configuration
        controller.intent = intent
        controller.delegate = self
    
        present(controller, animated: true)
    }
}

extension MyViewController: ChannelViewControllerDelegate {

    func channelViewControllerDidFinish(_ controller: ChannelViewController) {
        controller.dismiss(animated: true)
    }

    func channelViewController(_ controller: ChannelViewController, didTapAudioCallWith users: [String]) {
        print("Start a voice call with \(users)")
    }

    func channelViewController(_ controller: ChannelViewController, didTapVideoCallWith users: [String]) {
        print("Start a video call with \(users)")
    }
}
```

</td>
<td>

```swift
class MyViewController: UIViewController {

    func openChat(with user: String) {
        let controller = ChatViewController(intent: .participant(id: user), configuration: .init(audioButton: true, videoButton: true))
        controller.delegate = self
        present(controller, animated: true)
    }
}

extension MyViewController: ChatViewControllerDelegate {

    func chatViewControllerDidFinish(_ controller: ChatViewController) {
        controller.dismiss(animated: true)
    }

    func chatViewControllerDidTapAudioCallButton(_ controller: ChatViewController) {
        print("Start a voice call with \(controller.participants)")
    }

    func chatViewControllerDidTapVideoCallButton(_ controller: ChatViewController) {
        print("Start a video call with \(controller.participants)")
    }
}
```

</td>
</tr>
</table>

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

### UI customization

Starting from the 4 version, UI appearance can be customized from your **Dashboard** page. It is also possible to update the UI appearance client side using our updated APIs.
The new UI design implemented in our SDKs follows the Material 3 Design System guidelines.
Formatters have been removed from all UI components, now if you want to change how the name of an user is displayed you just need to change the **displayName** property of the [UserDetails][UserDetails] associated with an user. 
The [Theme][Theme] can now be changed in a single point, changes will be applied immediately to all UI components.

<table>
<tr>
<th> Version 3 </th>
<th> Version 4 </th>
</tr>
<tr>
<td>

```swift
class AppDelegate: UIApplicationDelegate {

    func application(_ application: UIApplication, 
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        Theme.default().accentColor = accentColor
        Theme.default().primaryBackgroundColor = UIColor.customBackground
        Theme.default().secondaryBackgroundColor = UIColor.customSecondary
        Theme.default().tertiaryBackgroundColor = UIColor.customTertiary

        //Bars
        Theme.default().barTranslucent = false
        Theme.default().barStyle = .black
        Theme.default().keyboardAppearance = .dark
        Theme.default().barTintColor = UIColor.customBarTintColor

        //Fonts
        Theme.default().navBarTitleFont = UIFont(name: "Roboto-Medium", size: 20)
        Theme.default().secondaryFont = UIFont(name: "Roboto-Light", size: 11)
        Theme.default().bodyFont = UIFont(name: "Roboto-Thin", size: 17)
        Theme.default().font = UIFont(name: "Roboto-Regular", size: 17)
        Theme.default().emphasisFont = UIFont(name: "Roboto-Bold", size: 17)
        Theme.default().mediumFontPointSize = 15
    }
}
```

</td>
<td>

```swift
class AppDelegate: UIApplicationDelegate {

    func application(_ application: UIApplication, 
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        var theme = Theme()
        theme.logo = .init(image: .init(light: URL(string: "https://www.myapp.com/logo-light.png")!, dark: URL(string: "https://www.myapp.com/logo-dark.png")!))
        theme.palette = .init(seed: UIColor.systemBlue) // This will create a material color scheme from the provided seed
        theme.typography = .init(regular: UIFont(name: "Roboto-Regular", size: UIFont.systemFontSize), medium: UIFont(name: "Roboto-Medium", size: UIFont.systemFontSize))
        KaleyraVideo.instance.theme = theme
    }
}
```

</td>
</tr>
</table>


[Config]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/config
[Conference]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conference
[ConferenceSettings]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conferencesettings
[Conversation]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/conversation
[CallViewController]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/callviewcontroller
[CallWindow]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/callwindow
[ChatViewController]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/chatviewcontroller
[UserDetails]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetails
[UserDetailsProvider]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetailsprovider
[InAppNotifications]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotifications
[InAppNotificationsDelegate]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/inappnotificationsdelegate
[Theme]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/theme

