This guide will show you how to handle incoming calls and how to show the Kaleyra Video call UI in your app for the Kaleyra Video iOS SDK 2.0 version. If you are looking for the 1.x guide please take a look [here][receiving-an-incoming-call-guide-1.x]

## Table of contents
- [Overview](#overview)
- [The HandleIncomingCallIntent](#the-handleincomingcallintent)
- [The CallWindow](#the-callwindow)
- [CallKit](#CallKit)
- [VoIP notifications](#voip-notifications)
- [Where to go from here](#where-to-go-from-here)
- [What's next](#whats-next)

## Overview

From now on we are assuming you read the previous guides regarding the call client initialization and its [lifecycle][call-client-lifecycle-guide]. We are also assuming the Bandyer call client is started.

The steps required to handle an incoming call are the following: 

1. **Register as an observer on the call client**
1. **Implement the `CallClientObserver` protocol `callClient:didReceiveIncomingCall:` method**
1. **Create or retrieve the call window**
1. **Provide a `HandleIncomingCallIntent` to the call window**


## The HandleIncomingCallIntent

When making an outgoing call you are required to create an intent that will contain all the information the SDK needs to place the outgoing call. The same is true when you need to handle an incoming call. The Kaleyra Video iOS SDK provides a [HandleIncomingCallIntent][handle-incoming-call-intent-doc-ref] you must instantiate and give to the Call window before the UI can be presented. The difference between a [BDKStartOutgoingCallIntent][start-outgoing-call-intent-doc-ref] and a [BDKIncomingCallHandlingIntent][handle-incoming-call-intent-doc-ref] is that the latter requires you to provide it a `call` [object][call-object-doc-ref]. 

## The CallWindow

Once you created the intent for the call, it's time to create the window where the call user interface will be presented. Starting from version 1.2.0 we introduced a subclass of UIWindow that will present the call UI in front of any content your app is displaying. This window will take care of creating and present a call view controller for you. In your code you need to do three things: create the call window (or retrieve it if you have created one already), provide the call window a configuration object, tell it to handle the previously created intent. 
As you might recall from the [Making an outgoing call][making-an-outgoing-call-guide] guide, the steps you need to make are the same that are needed to present the call user interface for an outgoing call. 
The code listing below are the same presented in the [Making an outgoing call][making-an-outgoing-call-guide] guide, with some small changes made for handling the incoming call received.

```swift
class MyViewController: UIViewController, CallClientObserver {

    //The call window instance must be created only once and kept alive keeping a reference to it
    lazy var callWindow: CallWindow = {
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
	
        //When the view loads we register as a client observer, in order to receive notifications about incoming calls received and client state changes.
        BandyerSDK.instance().callClient.add(observer: self, queue: .main)
    }
	
    public func callClient(_ client: CallClient, didReceiveIncomingCall call: Call) {
	//When the call client notify an incoming call is received we handle it showing the user interface for it
        handleIncoming(call)
    }
	
    func handleIncoming(_ call: Call) {
	//First we create the view controller configuration object
	let config = CallViewControllerConfiguration()
	let filePath = Bundle.main.path(forResource: "SIMULATOR MP4 VIDEO", ofType: "mp4")

	guard let path = filePath else {
	    fatalError("The fake file for the file capturer could not be found")
	}
		
	config.fakeCapturerFileURL = URL(fileURLWithPath:path)
		
	//Then we set the configuration object on the call window
	callWindow.setConfiguration(config)
		
	//We create the incoming call handling intent
	let intent = HandleIncomingCallIntent(call: call)
		
	//Finally, we present the call view controller on the window
    	callWindow.presentCallViewController(for: intent) { error in
            guard let error = error else { return }
            
            switch error {
            case let presentationError as CallPresentationError where presentationError.errorCode == CallPresentationErrorCode.anotherCallOnGoing.rawValue:
                //Another call is already in progress...
            default:
                //Configuration error...
            }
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
```objective-c
@implementation MyViewController

//The call window instance must be created only once and kept alive keeping a reference to it
- (BDKCallWindow *)callWindow
{
    if (!_callWindow)
    {
	if (BDKCallWindow.instance)
	{
	    _callWindow = BDKCallWindow.instance;
	} else
	{
	    //This will automatically save the new instance inside BDKCallWindow.instance.
	    _callWindow = [[BDKCallWindow alloc] init];
        }
	_callWindow.callDelegate = self;
    }
	
    return _callWindow;	
}

- (void)viewDidLoad
{
    [super viewDidLoad];

    //When the view loads we register as a client observer, in order to receive notifications about incoming calls received and client state changes.
    [BandyerSDK.instance.callClient addObserver:self queue:dispatch_get_main_queue()];
}

#pragma mark - BDKCallClientObserver 

- (void)callClient:(id <BDKCallClient>)client didReceiveIncomingCall:(id <BDKCall>)call
{
    //When the call client notify an incoming call is received we handle it showing the user interface for it
    [self handleIncomingCall:call];
}

- (void)handleIncomingCall:(id<BDKCall>)call
{
    //First we create the view controller configuration object
    BDKCallViewControllerConfiguration *config = [BDKCallViewControllerConfiguration new];

    NSURL *url = [NSURL fileURLWithPath:[[NSBundle mainBundle] pathForResource:@"SIMULATOR MP4 VIDEO" ofType:@"mp4"]];
    config.fakeCapturerFileURL = url;
    
    //Then we set the configuration object on the call window   
    [self.callWindow setConfiguration:config];

    //We create the incoming call handling intent
    BDKHandleIncomingCallIntent* intent = [[BDKHandleIncomingCallIntent alloc] initWithCall:call];

    //Finally, we present the call view controller on the window
    [self.callWindow presentCallViewControllerFor:intent completion:^(NSError * error) {
         if ([error.domain isEqualToString:BDKCallPresentationErrorDomain.value] && error.code == BDKCallPresentationErrorCodeAnotherCallOnGoing)
             {
                 //Another call is already in progress...
             }
             else if (error)
             {
                //Configuration error...
             }
    }];
}

#pragma mark - Call window delegate

- (void)callWindowDidFinish:(BDKCallWindow *)window
{
    self.callWindow.hidden = YES;
}

- (void)callWindow:(BDKCallWindow *)window openChatWith:(BDKOpenChatIntent *)intent
{
    NSLog(@"Open chat with intent %@", intent);
}

@end

```
**That's it!** You don't have to do anything fancy, just present the call UI and you're good to go.

## CallKit

As a side note, if you have enabled [CallKit][callkit-guide] support in the SDK, when an incoming call is received the native system UI will be always displayed even if your application is in foreground and active.

## VoIP notifications

If your app supports VoIP notifications, when an incoming call is received from notifications the call client will call the `CallClientObserver` protocol `callClient:didReceiveIncomingCall:` method as if it where an incoming call received when your app is in foreground.

## Where to go from here

If you followed our guides regarding the call client you should have now a complete integration with our call system. If you haven't already, we suggest you to take a look at our sample apps ([objective-c][objc-sample-apps] [swift][swift-sample-apps]) to see how to handle incoming calls in a real world app. 
You should be now ready to move to more advanced topics, like enabling CallKit support in your app, or start integrating the VoIP notifications.

## What's next

- [Customizing user information][customizing-user-information-guide]
- [CallKit][callkit-guide]
- [VoIP notifications][voip-guide]

[receiving-an-incoming-call-guide-1.x]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Receiving-an-incoming-call-1.x 
[call-client-lifecycle-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Call-client-life-cycle
[handle-incoming-call-intent-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.9.0/Classes/BDKHandleIncomingCallIntent.html
[start-outgoing-call-intent-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.9.0/Classes/BDKStartOutgoingCallIntent.html
[call-object-doc-ref]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/2.9.0/Protocols/BDKCall.html
[making-an-outgoing-call-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Making-an-outgoing-call
[callkit-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/CallKit
[voip-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/VOIP-notifications
[customizing-user-information-guide]: https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Customizing-user-information
[objc-sample-apps]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples-Objc
[swift-sample-apps]: https://github.com/KaleyraVideo/Video-iOS-SDK-Samples