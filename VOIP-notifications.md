Enabling VoIP push notifications is the only way your users can receive incoming calls while your application is not active in the foreground or suspended. In this document we will guide you through the steps needed to enable and support VoIP notifications in your app.

This guide shows you how to enable VoIP push notifications with the BandyerSDK version 1.2.0
If you need the guide for the previous versions of the BandyerSDK please refer to old revisions of this guide.

## Table of Contents:

- [Requirements](#requirements)
- [The server side](#the-server-side)
- [The client side](#the-client-side)
	- [Project setup](#project-setup)
	- [SDK configuration](#sdk-configuration)
	- [Getting the device push token](#getting-the-device-push-token)
	- [Notification payload key path](#notification-payload-key-path)
- [Sample apps](#sample-apps)
- [Where to go from here](#where-to-go-from-here)

## Requirements

VoIP push notifications requires [CallKit framework](https://developer.apple.com/documentation/callkit). If you haven't enabled CallKit in your app yet, head over to our [CallKit integration guide](https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/CallKit) before reading any further.

## The server side

The Bandyer platform does not handle the delivery of notifications on behalf of your application. It is up to you how to deliver notifications to your app. The Bandyer platform provides a set of web hooks you can subscribe to with your servers, in order to be notified about call events, such as calls being created, ended and so on.
Here below you'll find the bare minimum steps your server side code must perform in order to deliver voip push notifications to your app:

- Listen on "on_call_incoming" webhook coming from Bandyer. (Discover how your backend can be notified with upcoming call events registering event hook on_call_incoming [here](https://docs.bandyer.com/Bandyer-RESTAPI/#webhooks))
- Forward the data you have received via the webhook to APNS

## The client side

On the client side your code must perform only two task. First, configure the BandyerSDK providing the information it needs to handle the notification payload for you. Second, send the device push token received from the operating system to your server.

### Project setup

First of all, you must setup your project adding to your app target the push notification capability. You must enable push notification capability even if your app does not support regular push notifications, otherwise you won't receive VoIP push notifications either. If you have already set up your app to support regular push notifications, you can skip this chapter altogether. 

To enable push notifications in your app, open Xcode and select your app project file in the "project navigator" panel on the left side of your screen. Then, select your app target in Xcode main panel and select the "Signing & Capabilities" tab.

![push-notifications-step-1](img/push-notifications-step-1.png)

Then click on the "+ Capability" button in the upper left corner of the "Signing & Capabilities" tab, it should appear a dialog with a list of capabilities you can add to your app (if "Push Notifications" is not listed in the capabilities dialog, then you have already added the Push Notifications capability to your app). 
Finally double click on the "Push Notifications" entry and you are good to go.

![push-notifications-step-2](img/push-notifications-step-2.png) 

Eventually an entitlement file should have been added to your project and a "Push Notifications" capability entry should have been added in Xcode's "Signing & Capabilities" tab, like in the following screenshot.

![push-notifications-step-3](img/push-notifications-step-3.png)


### SDK configuration

The [BDKConfig](https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKConfig.html) object contains two properties that you must populate in order to support VoIP push notifications in your app. The first property is [pushRegistryDelegate](https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKConfig.html#/c:objc(cs)BDKConfig(py)pushRegistryDelegate), it expects an object conforming to [PKPushRegistryDelegate](https://developer.apple.com/documentation/pushkit/pkpushregistrydelegate) protocol; the provided object will be used by the BandyerSDK when setting up VoIP push notifications and it is responsible for handling the device push token received by the operating system. The second property is [notificationPayloadKeyPath](https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKConfig.html#/c:objc(cs)BDKConfig(py)notificationPayloadKeyPath), it contains the key path where the BandyerSDK will look for the incoming call information contained within the voip push notification payload.

### Getting the device push token

The object conforming to [PKPushRegistryDelegate](https://developer.apple.com/documentation/pushkit/pkpushregistrydelegate) you provided during BandyerSDK configuration will be called whenever the device push token is updated by the system. It is up to you to deliver the token received to your back-end system. 
Here a simple snippet of code showing you how the [PKPushRegistryDelegate](https://developer.apple.com/documentation/pushkit/pkpushregistrydelegate) looks like:

```objective-c
- (void)pushRegistry:(PKPushRegistry *)registry didUpdatePushCredentials:(PKPushCredentials *)pushCredentials forType:(PKPushType)type
{
    //Send the device token to your notification delivery system
}
```

```swift
func pushRegistry(_ registry: PKPushRegistry, didUpdate pushCredentials: PKPushCredentials, for type: PKPushType) {
    //Send the device token to your notification delivery system
}

```
### Notification payload key path

The voip push notification payload received by your app is just a simple dictionary containing the information your server sent to APNS. The BandyerSDK needs to know where to look for the information it cares about. For example, let's pretend your device receives the following payload in a VoIP push notification:

```json
{
   "aps":{
      "alert":"Foo",
      "badge":9,
      "sound":"foo.aiff"
   },
   "data":{
      "foo":"bar",
      "bandyer":{
         "initiator":"usr_e39b045f215f",
         "users":[
            {
               "user":{
                  "companyId":"4bf3fe3d-7775-422a-9463-93554a60d2c2",
                  "userAlias":"enrico_1",
                  "firstName":"",
                  "lastName":"",
                  "email":null,
                  "image":"",
                  "role":80,
                  "status":"online",
                  "canVideo":true
               },
               "status":"invited"
            },
            {
               "user":{
                  "companyId":"4bf3fe3d-7775-422a-9463-93554a60d2c2",
                  "userAlias":"usr_e39b045f215f",
                  "firstName":"",
                  "lastName":"",
                  "email":"",
                  "image":"",
                  "role":80,
                  "status":"online",
                  "canVideo":true
               },
               "status":"invited"
            }
         ],
         "roomAlias":"room_d86dc2065fd5",
         "options":{
            "duration":0,
            "record":false,
            "creationDate":"2019-01-14T15:49:38.752Z",
            "callType":"audio_video"
         }
      }
   }
}
```

The BandyerSDK must be told where to look for the incoming call information it needs to process. Here comes into play the [notificationPayloadKeyPath](https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/BDKConfig.html#/c:objc(cs)BDKConfig(py)notificationPayloadKeyPath) property you set when you configured the BandyerSDK. If you set "data.bandyer" as the key path during the SDK configuration, the BandyerSDK will be able to extract the information needed from the notification received, otherwise it won't be able to do it.

The Bandyer cares about information in the following format:

```json
{
    "initiator": "usr_e39b045f215f",
    "users": [
      {
        "user": {
          "companyId": "4bf3fe3d-7775-422a-9463-93554a60d2c2",
          "userAlias": "enrico_1",
          "firstName": "",
          "lastName": "",
          "email": null,
          "image": "",
          "role": 80,
          "status": "online",
          "canVideo": true
        },
        "status": "invited"
      },
      {
        "user": {
          "companyId": "4bf3fe3d-7775-422a-9463-93554a60d2c2",
          "userAlias": "usr_e39b045f215f",
          "firstName": "",
          "lastName": "",
          "email": "",
          "image": "",
          "role": 80,
          "status": "online",
          "canVideo": true
        },
        "status": "invited"
      }
    ],
    "roomAlias": "room_d86dc2065fd5",
    "options": {
      "duration": 0,
      "record": false,
      "creationDate": "2019-01-14T15:49:38.752Z",
      "callType": "audio_video"
    }
}
```

## Sample apps

We created two apps, one in [objective-c](https://github.com/Bandyer/Bandyer-iOS-SDK-Samples/tree/master/CallKit-Voip-Example) and one in [swift](https://github.com/Bandyer/Bandyer-iOS-SDK-Samples-Swift/tree/master/CallKit-Voip-Example) to show you how to integrate the BandyerSDK with support for VoIP push notifications in your app. The two apps show you how to enable CallKit and VoIP push notifications because they go hand to hand. Starting from iOS 13, VoIP push notifications require CallKit to work.

## Where to go from here

You should now have a better understanding of how to integrate VoIP push notifications in your app. If you haven't already you should take a look at our [Receiving an incoming call](https://github.com/Bandyer/Bandyer-iOS-SDK/wiki/Receiving-an-incoming-call) guide that will show you how to handle an incoming call in your app.
