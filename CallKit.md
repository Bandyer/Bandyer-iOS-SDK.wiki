# CallKit

The Bandyer iOS SDK has built-in support for **CallKit** framework. The SDK leverages the power of **CallKit** framework allowing your app to seamlessly integrate with the iOS call system. The SDK will take care of interfacing with CallKit framework without you to know how CallKit works or that it exists at all. Well, sort of... there are a few caveats that must be taken into account. First and foremost, CallKit framework is not a required SDK dependency, so your app must link CallKit if you want to enable the support for it. Second, the iOS call UI requires CallKit clients to provide call parties information to be shown to the end user when making a call or when an incoming call is received. In this document we are going to guide you through the steps that must be taken in order to enable CallKit in the Bandyer SDK.

## Linking CallKit

As mentioned early, **CallKit.framework** is an optional SDK dependency. In order for the SDK to be aware of it, you must link your app against **CallKit.framework**. 
To do so, open up your App project in **Xcode** and select your App .xcodeproj file in the "Project Navigator" panel. Then, under the "General" tab, move to "Linked frameworks and Libraries" and select the "plus" icon. In the dialog panel that has open up, select **CallKit.framework** and click on the "Add" button.
Now **CallKit.framework** should be listed in the "Linked Frameworks and Libraries" list.

## Required App background modes

In order for CallKit to work properly the app background modes must be updated to let the system know that your App supports VOIP communication. This trivial step must be done once and then you can almost forget about it, but it is extremely important otherwise CallKit is not going to work. 
The easiest way to enable background modes is adding those capabilities through Xcode. Otherwise you can add those capabilities in your App Info.plist file by yourself.
The required background modes needed to make CallKit work are: `audio` and `voip`. 
You can enable them in Xcode's Capabilities panel of your App. Make sure "Background modes" switch is on and both "Audio, AirPlay and Picture in Picture" and "Voice over IP" checkboxes are enabled.

## Configuring the SDK

Although linking the **CallKit.framework** should be sufficient to enable support in the SDK, you might need to customize the system call UI, to do that you should provide your custom data to the SDK Configuration object. We will show you how to do it in the code section below.
Let's pretend, we are configuring the Bandyer SDK in the `UIApplicationDelegate`'s `application:didFinishLaunchingWithOptions:` method. The following snippet of code will help you customize the system call UI:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKEnvironment *env = BDKEnvironment.production;
    BDKConfig *config = [BDKConfig new];
    config.environment = env;
    
    //The following statement is going to change the name of the app that is going to be shown by the system call UI.
    //If you don't set this value during the configuration, the SDK will look for to the value of the 
    //CFBundleDisplayName key (or the CFBundleName, if the former is not available) found in your App Info.plist 
    config.nativeUILocalizedName = @"My wonderful app";

    //The following statement is going to change the ringtone used by the system call UI when an incoming call
    //is received. You should provide the name of the sound resource in the app bundle that is going to be used as 
    //ringtone. If you don't set this value, the SDK will use the default system ringtone.
    config.nativeUIRingToneSound = @"MyRingtoneSound";

    //The following statements are going to change the app icon shown in the system call UI. When the user answers
    //a call from the lock screen or when the app is not in foreground and a call is in progress, the system 
    //presents the system call UI to the end user. One of the buttons gives the user the ability to get back into your
    //app. The following statements allows you to change that icon.
    //Beware, the configuration object property expects the image as an NSData object. You must provide a side 
    //length 40 points square png image.
    //It is highly recommended to set this property, otherwise a "question mark" icon placeholder is used instead.
    UIImage *callKitIconImage = [UIImage imageNamed:@"callkit_icon"];
    config.nativeUITemplateIconImageData = UIImagePNGRepresentation(callKitIconImage);

    //Then we initialize the SDK as shown in the "Getting Started" guide.
    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];

    return YES;
}

```

## Customizing contacts handles

Bandyer SDKs are designed to work with the bare minimum information about a user, this means that user contact information like first name, last name, email and so on, are not available in the SDK. We refer to a user in the Bandyer platform through hers/his "user alias", which is an alphanumeric string unique within a company (you can think of it as a slug). This approach has the advantage that we don't store any user information on our back-end, nor we send user's information on the network, but it has one drawback, whenever the end user has to be presented with contact information about another user, the only information when can show her/him is an "user alias". This holds also true for CallKit. Whenever the system call UI is presented to the end-user, we must provide it an handle object that has the purpose (in CallKit land) of identifying a contact in the end-user's address book.

### TL;DR

CallKit needs [CXHandle](https://developer.apple.com/documentation/callkit/cxhandle) objects to identify a contact inside the end-user address book. When an incoming or outgoing call is going to be processed by CallKit, the Bandyer SDK must provide those CXHandle objects to it. In order to create CXHandle objects with meaningful user information, the SDK must be provided an object that is able to create CXHandle objects from "user aliases". The `BCXHandleProvider` protocol serves this purpose. You should create or provide an instance of an object conforming to this protocol when the SDK is being configured. 
Here we are going to show you how to configure the sdk and how a possible implementation of the `BCXHandleProvider` looks like.

```objective-c

//The application delegate method where we are going to config the sdk
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKEnvironment *env = BDKEnvironment.production;
    BDKConfig *config = [BDKConfig new];
    config.environment = env;
    
    //Previous configuration code [...]
	
    //This statement is needed to inform CallKit which kind of CXHandle types it should expect
    config.supportedHandleTypes = [NSSet setWithArray:@[@(CXHandleTypeEmailAddress), @(CXHandleTypeGeneric)]]

    //Here we are pretending an HandleProvider class exists and conforms to BCXHandleProvider protocol. The instance provided to the SDK will be used when the system call UI must be shown to the end-user. 
    config.handleProvider = [[HandleProvider alloc] init];
	
    //Then we initialize the SDK as shown in the "Getting Started" guide.
    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];

    return YES;
}

//Here we create a dummy object showing you how an HandleProvider can be implemented

@interface HandleProvider : NSObject <BCXHandleProvider>

//Let's pretend this object allow us to access some kind of storage service
@property (nonatomic, strong) id storage;

@end

@implementation HandleProvider

- (void)handleForAliases:(nullable NSArray<NSString *> *)aliases
        completion:(nonnull void (^)(CXHandle *_Nonnull))completion
{
    CXHandle *handle = nil;
    NSMutableArray *contacts = [NSMutableArray array];

    for (NSString *alias in aliases)
    {
        //Here we fetch the contact object identified by "alias" from the storage service
        Contact *c = [self.storage fetchContact:alias];
        [contacts addObject:c];
    }

    NSMutableArray *handles = [NSMutableArray arrayWithCapacity:contacts.count];

    for (Contact *contact in contacts)
    {
        //Here we store every contact's fullname in an array for later use.
        //We are assuming that every contact has a fullname and any nil value won't be returned by the fullName method
        [handles addObject:contact.fullName];
    }

    //We create a generic handle merging all contacts full name separated by a comma
    handle = [[CXHandle alloc] initWithType:CXHandleTypeGeneric value:[contacts componentsJoinedByString:@", "]];

    //Then we complete the task calling the completion block
    completion(handle);
}

@end

```
> Beware, the `handleForAliases:completion:` method has about **500 milliseconds** to perform its task. If the completion block is called after  that threshold it will be ignored. 
> The method is called on a background queue, you should take that into account if you need to access resources that have threading concerns.
