# Camera and Microphone permissions

Apps that requires access to camera or microphone must be granted access to those devices explicitly by the user before they can access them, otherwise the system will abort the App process. Apps using the Bandyer SDK are no exception, but the SDK is going to take care of it for you automatically the first time it needs to access the camera device or the microphone device. 
Since iOS 10, app developers are required to add a textual usage description that will be added to the system alerts prompted to the user. 
You must add `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` keys with the corresponding strings that will be prompted to the user in your App **Info.plist**.

**This is the only step the SDK requires you to do**.

# Notification permissions

If your app relies on the features provided by the [CallKit](https://developer.apple.com/documentation/callkit) framework, it is highly recommended you also enable [VOIP notifications](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html) in your app, making it able to receive incoming calls even when your app is not in foreground. At the time of this writing, VOIP notifications don't require you to request explicit permission to the end-user. This is not true for standard push notifications though.