# Getting started

To begin making calls to the Bandyer platform, you need first to obtain credentials for your app. In order to do so, you must contact our sales department. Head over to our [website](#https://www.bandyer.com) or contact us at <mailto:info@bandyer.com>.

## SDK configuration
Once you obtained your credentials, you must set up and initialize the sdk singleton in your app. Below, we are going to show you how to initialize the sdk singleton in your AppDelegate, but you can initialize it wherever you want to.

``` objective-c
//Import the sdk umbrella header
#import <BandyerSDK/BandyerSDK.h>

@implementation AppDelegate

#define APP_ID @"PUT_YOUR_APP_ID_HERE"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	 //The default environment is production
    BDKEnvironment *env = BDKEnvironment.sandbox;
    BDKConfig *config = [BDKConfig new];
    config.environment = env;

    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];

    return YES;
}

@end

```

## Starting the call client

Once the SDK has been initialized, you must start the call client in order to be able to receive incoming calls, or make outgoing calls. Again, we show you how to do it in the AppDelegate, but you can do it wherever you want to.

```objective-c
//Import the SDK umbrella header
#import <BandyerSDK/BandyerSDK.h>

@implementation AppDelegate

#define APP_ID @"PUT_YOUR_APP_ID_HERE"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	 //The default environment is production
    BDKEnvironment *env = BDKEnvironment.sandbox;
    BDKConfig *config = [BDKConfig new];
    config.environment = env;

    [BandyerSDK.instance initializeWithApplicationId:APP_ID config:config];
    
    //Before starting the call client, you should register as an observer 
    //in order to receive notifications about the call client changing state or 
    //when an incoming call has been received
    [BandyerSDK.instance.callClient addObserver:self queue:dispatch_get_main_queue()];
    
    //In order to start the call client you must provide a user alias identifying the 
    //user in Bandyer platform. 
    [BandyerSDK.instance.callClient start:@"PUT_YOUR_USER_ALIAS_HERE"];

    return YES;
}

// Call client observer method
- (void)callClientDidStart:(id <BCXCallClient>)client
{
	//When this method is invoked your app is ready to receive or make calls.
}


@end

```
When the call client notifies its observers that it has started, your app is ready to receive incoming calls or make outgoing calls.

## Making an outgoing call

In order to make an outgoing call, you must instantiate a `BDKCallViewController`, either programmatically or via storyboard, and hand it a `BDKMakeCallIntent`. The following snippet shows you how to do it, we are pretending this snippet is used in a view controller.

```objective-c

// 1 - First we create a configuration object for the controller. This object can be used to customize the behaviour of the view controller we are about to create.
BDKCallViewControllerConfiguration *config = [[BDKCallViewControllerConfiguration alloc] init];

// 2 - Then we create the view controller. You are not constrained to create it programmatically, you might want to create it in your storyboard for example.
BDKCallViewController *controller = [[BDKCallViewController alloc] init];

// 3 - We register as the view controller delegate, in order to be notified when we should dismiss it.
controller.delegate = self;

// 4 - We pass the configuration object to the view controller before the controller's view has been loaded.
[controller setConfiguration:config];

// 5 - We make the intent object which will encapsulate all the data needed to start an outgoing call.
BDKMakeCallIntent *intent = [BDKMakeCallIntent intentWithCallee:@[@"callee1",@"callee2"] type:BDKAudioVideoCallType record:NO maximumDuration:0];

// 6 - We signal the view controller that it should handle the intent provided. We must provide an intent before the view controller's view has been loaded.
[controller handleIntent:self.intent];

// 7 - Finally, we present the view controller.
[self presentViewController:controller animated:YES completion:NULL];

``` 
It should be noted that the client must be **started** and in `running` state before an outgoing call can be made.

## Receiving Incoming calls

Incoming calls can be received while the application is in foreground and active, or when the application is not active in background or suspended. In the former case the sdk client will receive an incoming call event when it is connected with Bandyer back-end server. In the latter case, it will receive a VOIP notification through APNS (more on this later). It does worth noting that handling voip notifications requires you to setup communication with APNS from your back-end system, which is beyond the scope of this document. We will show you only how to handle VOIP notifications on client side on a dedicated section of this document. 
Here, we are going to show you how to handle incoming call while the app is in foreground and active.

```objective-c
- (void)callClient:(id <BCXCallClient>)client didReceiveIncomingCall:(id <BCXCall>)call
{
	// 1 - First we create a configuration object for the controller. This object can be used to customize the behaviour of the view controller we are about to create.
	BDKCallViewControllerConfiguration *config = [[BDKCallViewControllerConfiguration alloc] init];
	
	// 2 - Then we create the view controller. You are not constrained to create it programmatically, you might want to create it in your storyboard for example.
	BDKCallViewController *controller = [[BDKCallViewController alloc] init];
	
	// 3 - We register as the view controller delegate, in order to be notified when we should dismiss it.
	controller.delegate = self;
	
	// 4 - We pass the configuration object to the view controller before the controller's view has been loaded.
	[controller setConfiguration:config];
	
	// 5 - We make an incoming call intent object 
	BDKIncomingCallHandlingIntent *intent = [[BDKIncomingCallHandlingIntent alloc] init];
	
	// 6 - We signal the view controller that it should handle the intent provided. We must provide an intent before the view controller's view has been loaded.
	[controller handleIntent:self.intent];
	
	// 7 - Finally, we present the view controller.
	[self presentViewController:controller animated:YES completion:NULL];
}

``` 
It should be noted that the client must be **started** and in `running` state before an incoming call can be answered.
