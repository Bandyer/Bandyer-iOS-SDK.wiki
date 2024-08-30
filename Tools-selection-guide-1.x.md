Starting from 1.7.0 version the BandyerSDK allows you to selectively enable or disable some of the call tools it provides. At the moment only the whiteboard and the filesharing tools can be enabled or disabled. 

## Table of contents
- [Whiteboard tool](#whiteboard-tool)
- [Filesharing tool](#filesharing-tool)

## Whiteboard tool

In order to opt-out the whiteboard tool, you must provide a [BDKWhiteboardToolConfiguration][whiteboard-config-doc] configuration object to the [BDKConfig][config-whiteboard-doc] object provided during the BandyerSDK initialisation. The [BDKWhiteboardToolConfiguration][whiteboard-config-doc] provides two factory methods, you can use to disable or enable the whiteboard tool. The [disabled][whiteboard-disabled-method] factory method, disables the whiteboard tool altogether, whereas the [enabledWithUploadEnabled:][whiteboard-enabled-method] method enables the whiteboard tool and uses the flag provided as argument to enable or disable the file upload tool provided by the Whiteboard.
The whiteboard tool is enabled by the default if you don't provide any configuration object.

The following code snippets will show you how you disable the whiteboard tool in your app:

```swift
import Bandyer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        let config = BDKConfig()
        config.environment = .sandbox
        config.whiteboardConfiguration = WhiteboardToolConfiguration.disabled()
        BandyerSDK.instance().initialize(withApplicationId: "YOUR APP ID", config: config)

        return true
    }
}
```

```objective-c
#import "AppDelegate.h"

#import <Bandyer/Bandyer.h>

@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKConfig *config = [BDKConfig new];
    config.environment = BDKEnvironment.sandbox;
    config.whiteboardConfiguration = [BDKWhiteboardToolConfiguration disabled];
    [BandyerSDK.instance initializeWithApplicationId:@"YOUR APP ID" config:config];

    return YES;
}

@end
```

The following code snippets will show you how you can enable the whiteboard tool but disable the whiteboard upload tool:

```swift
import Bandyer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        let config = BDKConfig()
        config.environment = .sandbox
        config.whiteboardConfiguration = WhiteboardToolConfiguration.enabled(withUploadEnabled: false)
        BandyerSDK.instance().initialize(withApplicationId: "YOUR APP ID", config: config)

        return true
    }
}
```

```objective-c
#import "AppDelegate.h"

#import <Bandyer/Bandyer.h>

@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKConfig *config = [BDKConfig new];
    config.environment = BDKEnvironment.sandbox;
    config.whiteboardConfiguration = [BDKWhiteboardToolConfiguration enabledWithUploadEnabled:NO];
    [BandyerSDK.instance initializeWithApplicationId:@"YOUR APP ID" config:config];

    return YES;
}

@end
```

## Filesharing tool

In order to opt-out the filesharing tool, you must provide a [BDKFileshareToolConfiguration][fileshare-config-doc] configuration object to the [BDKConfig][config-fileshare-doc] object provided during the BandyerSDK initialisation. The [BDKFileshareToolConfiguration][fileshare-config-doc] provides two factory methods analogous to the [BDKWhiteboardToolConfiguration][whiteboard-config-doc] object. The [disabled][fileshare-disabled-method] factory method, disables the fileshare tool altogether. The fileshare tool is enabled by the default if you don't provide any configuration object.

The following snippets of code will show you how you can disable the fileshare tool in your app:

```swift
import Bandyer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        let config = BDKConfig()
        config.environment = .sandbox
        config.fileshareConfiguration = FileshareToolConfiguration.disabled()
        BandyerSDK.instance().initialize(withApplicationId: "YOUR APP ID", config: config)

        return true
    }
}
```

```objective-c
#import "AppDelegate.h"

#import <Bandyer/Bandyer.h>

@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    BDKConfig *config = [BDKConfig new];
    config.environment = BDKEnvironment.sandbox;
    config.fileshareConfiguration = [BDKFileshareToolConfiguration disabled];
    [BandyerSDK.instance initializeWithApplicationId:@"YOUR APP ID" config:config];

    return YES;
}

@end
```

[config-whiteboard-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKConfig.html#/c:objc(cs)BDKConfig(py)whiteboardConfiguration
[config-fileshare-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKConfig.html#/c:objc(cs)BDKConfig(py)fileshareConfiguration
[whiteboard-config-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKWhiteboardToolConfiguration.html
[whiteboard-disabled-method]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKWhiteboardToolConfiguration.html#/c:objc(cs)BDKWhiteboardToolConfiguration(cm)disabled
[whiteboard-enabled-method]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKWhiteboardToolConfiguration.html#/c:objc(cs)BDKWhiteboardToolConfiguration(cm)enabledWithUploadEnabled:
[fileshare-config-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKFileshareToolConfiguration.html
[fileshare-disabled-method]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/1.7.3/Classes/BDKFileshareToolConfiguration.html#/c:objc(cs)BDKFileshareToolConfiguration(cm)disabled