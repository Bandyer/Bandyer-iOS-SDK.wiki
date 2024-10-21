This guide will introduce you to the changes made to the KaleyraVideo SDK 4.0 version. 

## Table of contents
- [What's new](what-s-new)
  - [Framework name](#framework-name)
  - [Minimum deployment target](#minimum-deployment-target)
  - [Objective-c support](#objective--c-support)
- [Migrating to 4.0](#migrating-to-4-0)

### What's new

#### Framework name

The framework has been renamed from "Bandyer" to "KaleyraVideoSDK". This means you may need to change how the framework is retrieved from the most used package managers. 

##### SPM

The github repository has moved from https://github.com/Bandyer/Bandyer-iOS-SDK to https://github.com/KaleyraVideo/VideoiOSSDK, you shouldn't change the package url, but in case this should be needed you can change the package URL from the Xcode interface.

##### Cocoapods

In your application Podfile you required to change the pod name from **Bandyer** to **KaleyraVideoSDK++ and you should also update the platform version to 15.0. 
Let's pretend the following Podfile is your application's Podfile:

```ruby
use_frameworks!

target 'MyApp' do
  platform :ios, '10.0'

  pod 'Bandyer'
end

```
It should become:

```ruby
use_frameworks!

target 'MyApp' do
  platform :ios, '15.0'

  pod 'KaleyraVideoSDK', '~> 4.0'
end
```

##### Import

You must also change how the framework is imported in your swift files like so:

```swift
import KaleyraVideoSDK
```

#### Minimum deployment target

The **Kaleyra Video SDK** changed its deployment target from iOS 12.0 to iOS 15.0.

#### Objective-c support

The 4.0 version drops support to objective-c. The framework is completely written in swift


### Migrating to 4.0

#### User Details

[UserDetails][UserDetails] now have three properties representing user's display information:

- **displayName**: the name displayed by the SDK when referring to the user
- **imageURL**: the URL of the user's profile image
- **handle**: The CallKit handle representing the user in the system call UI.

The [UserDetailsProvider][UserDetailsProvider] protocol has changed as well requiring only one method to be implemented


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

```swift
func provideDetails(_ userIds: [String], completion: @escaping (Result<[KaleyraVideoSDK.UserDetails], Error>) -> Void) {
    completion(.success(userIds.map {
        let contact = findContact(userID: $0)
        return .init(userID: $0, displayName: contact?.fullName, imageURL: contact?.profileImageURL, handle: contact?.fullName.map { .init(type: .generic, value: $0) })
    }))
}
```

[UserDetails]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetails
[UserDetailsProvider]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.0.0/documentation/kaleyravideosdk/userdetailsprovider
