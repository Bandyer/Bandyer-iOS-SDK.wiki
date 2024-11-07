This guide will discuss how you can customize the appeareance of the Kaleyra Video Call and Chat user interface changing the user information shown to the end user while taking a call or messaging through the Kaleyra Video 3.0 version. If you are looking at the guide for 2.x versions please take a look at this [guide][customizing-user-information-guide-2.x] instead.

## Table of contents

- [User alias](#user-alias)
- [Fetching user information](#fetching-user-information)
- [CallKit contact handles](#callkit-contact-handles)
- [What's next](#whats-next)

## User alias

Kaleyra Video SDKs are designed to work with the bare minimum information about a user, this means that user contact information like first name, last name, email and so on, are not available in the SDK. We refer to a user in the Kaleyra Video platform through hers/his "userId", which is an alphanumeric string unique within a company (you can think of it as a slug). This approach has the advantage that we don't store any user information on our back-end, nor we send user's information over the network, but it has one drawback, whenever the end user has to be presented with contact information about another user, the only information when can show her/him is an "user alias".

![custom-user-info-1](img/3/userdetails/custom-user-info-1.png)

As you can see from the image above, when the call user interface is presented to the user, the Kaleyra Video will show the user id of the user by default, because it doesn't have any other information to show about the user being called.
In order for the SDK to show some other user information it must be given those information and it must be told how to present them.  

## Fetching user information

The Kaleyra Video provides a protocol named [UserDetailsProvider][user-details-provider-doc-ref] which serve the purpose of "retrieving" the user information to be displayed when the call or the chat user interface is displayed to the end-user. In order for the Kaleyra Video to use it, you must conform one of your class to the [UserDetailsProvider][user-details-provider-doc-ref] protocol and provide an instance of that class to the Kaleyra Video SDK before initializing it or to the call (or chat) view controller configuration object before presenting it. 
The following snippet of code shows how the [UserDetailsProvider][user-details-provider-doc-ref] protocol can be implemented:

<details>

<summary>Swift example</summary>

```swift
import Foundation
import CallKit
import Bandyer

class Provider: UserDetailsProvider {
    private let addressBook: AddressBook
    
    init(_ addressBook: AddressBook) {
        self.addressBook = addressBook
    }

    func provideDetails(_ userIds: [String], completion: @escaping ([UserDetails]) -> Void) {
        var details = [UserDetails]()
        for userId in userIds {
            let contact = addressBook.findContact(userId: userId)
            let detail = UserDetails(userID: userId, firstname: contact?.firstName, lastname: contact?.lastName, email: contact?.email, imageURL: contact?.profileImageURL)
            details.append(detail)
        }
        
        completion(details)
    }
    
    func provideHandle(_ userIds: [String], completion: @escaping (CXHandle) -> Void) {
        [...]
    }

}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
#import "Provider.h"
#import "Contact.h"
#import "AddressBook.h"

#import <Bandyer/Bandyer.h>
#import <CallKit/CallKit.h>

@implementation Provider

- (instancetype)initWithAddressBook:(AddressBook *)addressBook
{
    self = [super init];

    if (self)
    {
        _addressBook = addressBook;
    }

    return self;
}

- (void)provideDetails:(NSArray<NSString *> *)userIds completion:(void (^)(NSArray<BDKUserDetails *> * _Nonnull))completion
{
    NSMutableArray<BDKUserDetails *> *details = [NSMutableArray arrayWithCapacity:userIds.count];

    for (NSString *userId in userIds)
    {
        Contact *contact = [self.addressBook contactForAlias:alias];
        BDKUserDetails *detail = [[BDKUserDetails alloc] initWithUserID:userId
                                                           firstname:contact.firstName
                                                            lastname:contact.lastName
                                                               email:contact.email
                                                            imageURL:contact.profileImageURL];
        [details addObject: detail];
    }

    completion(details);
}

- (void)provideHandle:(NSArray<NSString *> *)userIds completion:(void (^)(CXHandle * _Nonnull))completion
{
    [...]
}

@end

```

</details>

In the above snippet of code, we are pretending there's a class in our app named "AddressBook" which contains "Contact" information for any user. The class `Provider` conforms to the SDK protocol and creates an array of [UserDetails][user-details-doc-ref] getting the information from the "AddressBook" and then calls the completion block to signal the Kaleyra Video SDK it finished gathering the user information the SDK requested.
In order for the Kaleyra Video SDK to use an instance of the "Provider" class we created, we must provide it to the `userDetailsProvider` [property][user-details-provider-property-doc-ref] on the Kaleyra Video singleton [instance][bandyersdk-singleton-instance-doc-ref].
Eventually, the final result looks like this:

![custom-user-info-2](img/3/userdetails/custom-user-info-2.png)

## CallKit contact handles

As you might have noticed, the [UserDetailsProvider][user-details-provider-doc-ref] requires you to implement two methods. The `provideHandle(_:, completion:)` method is needed by the SDK when `CallKit` support is enabled and the SDK needs to update the native system UI with user information.
[CallKit][callkit-doc-ref] needs [CXHandle][cxhandle-doc-ref] objects to identify a contact inside the end-user address book. When an incoming or outgoing call is going to be processed by [CallKit][callkit-doc-ref], the Bandyer SDK must provide those [CXHandle][cxhandle-doc-ref] objects to it. In order to create [CXHandle][cxhandle-doc-ref] objects with meaningful user information, the SDK must be provided an [UserDetailsProvider][user-details-provider-doc-ref] object that is able to create [CXHandle][cxhandle-doc-ref] objects from "user aliases". The following snippets of code will show you how your class conforming to the [UserDetailsProvider][user-details-provider-doc-ref] might create those [CXHandle][cxhandle-doc-ref] objects.

<details>

<summary>Swift example</summary>

```swift
import Foundation
import CallKit
import Bandyer

class Provider: UserDetailsProvider {
    private let addressBook: AddressBook
    
    init(_ addressBook: AddressBook) {
        self.addressBook = addressBook
    }

    func provideDetails(_ userIds: [String], completion: @escaping ([UserDetails]) -> Void) {
        [...]
    }
    
    func provideHandle(_ userIds: [String], completion: @escaping (CXHandle) -> Void) {
        let contacts = addressBook.findContacts(userIds: userIds)
        let names = contacts.compactMap({$0.value.fullName})
        let handle = CXHandle(type: .generic, value: names.joined(separator: ", "))
        completion(handle)
    }

}
```

</details>

<details>

<summary>Objective-c example</summary>

```objective-c
#import "Provider.h"
#import "Contact.h"
#import "AddressBook.h"

#import <Bandyer/Bandyer.h>
#import <CallKit/CallKit.h>

@implementation Provider

- (instancetype)initWithAddressBook:(AddressBook *)addressBook
{
    self = [super init];

    if (self)
    {
        _addressBook = addressBook;
    }

    return self;
}

- (void)provideDetails:(NSArray<NSString *> *)userIds completion:(void (^)(NSArray<BDKUserDetails *> * _Nonnull))completion
{
    [...]
}

- (void)provideHandle:(NSArray<NSString *> *) userIds completion:(void (^)(CXHandle * _Nonnull))completion
{   
    NSArray<Contact*> *contacts = [self.addressBook findContactsByUserIds: userIds];
    NSMutableArray<NSString*> *names = [NSMutableArray array];
    for (Contact *contact in contacts) {
       NSString *name = [contact fullName];
       if (name != nil)
            [names addObject:name];
    }
    NSString *value = [names componentsJoinedByString:@", "];
    CXHandle *handle = [[CXHandle alloc] initWithType:CXHandleTypeGeneric value:value];
    completion(handle);
}

@end

```

</details>

Eventually, the final result should look like this: 

![CallKit handle](img/3/callkit/callkit-handle-populated.png) 

## What's next

- [CallKit][callkit-guide-ref]
- [VoIP notifications][voip-notifications-guide-ref]

[user-details-provider-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Protocols/UserDetailsProvider.html
[user-details-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/UserDetails.html
[bandyersdk-singleton-instance-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/3.12.1/Classes/BandyerSDK.html
[callkit-doc-ref]: https://developer.apple.com/documentation/callkit
[cxhandle-doc-ref]: https://developer.apple.com/documentation/callkit/cxhandle
[callkit-guide-ref]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/CallKit-3.x
[contact-handles-guide-ref]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/CallKit-3.x#contact-handles
[voip-notifications-guide-ref]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/VOIP-notifications-3.x
[customizing-user-information-guide-2.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information-2.x