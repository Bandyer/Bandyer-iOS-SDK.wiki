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

#### Setup

First and foremost, the 3.0.0 version changed how you setup the Kaleyra Video and its features completely. You cannot create a [Config][config-doc-ref] objects directly anymore, now you use a set of **builder** objects that will guide you in the process of creating the configuration object.