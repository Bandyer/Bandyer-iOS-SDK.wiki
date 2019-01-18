If you use the [CallKit framework](https://developer.apple.com/documentation/callkit) it is highly recommended to enable VOIP notifications in your app. 
Enabling VOIP notifications it's a trivial task, head over to [Apple developer center](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html) and follow their guide which explains the steps you should follow to enable VOIP notification capability in your app. 
Before we show you how VOIP notifications can be handled by the Bandyer SDK it is important to point out that the SDK does not manage the delivery of notifications to your app, nor it handles device push tokens.
The following snippet of code is going to show you how notification payload can be passed to the SDK.

```objective-c
- (void)pushRegistry:(PKPushRegistry *)registry didUpdatePushCredentials:(PKPushCredentials *)pushCredentials forType:(PKPushType)type
{
    //Send the device token to your notification delivery system
}

- (void)pushRegistry:(PKPushRegistry *)registry didReceiveIncomingPushWithPayload:(PKPushPayload *)payload forType:(PKPushType)type
{
    //First we check the state of the call client. If the call client is not running it cannot handle the notification
    //You should make sure the client is up and running before hand it the notification payload
    if (BandyerSDK.instance.callClient.state == BCXCallClientStateRunning)
    {
        //Then we extract the payload the SDK expects
        NSDictionary *dictionaryPayload = payload.dictionaryPayload;
        NSDictionary *incomingCallPayload = [dictionaryPayload valueForKeyPath:@"PUT THE KEYPATH TO THE PAYLOAD RECEIVED FROM BANDYER BACKEND SYSTEM HERE"];

        //Finally, we ask the SDK to handle the notification payload
        [BandyerSDK.instance.callClient handleNotification:incomingCallPayload];
        
        //If the notification payload can be handled the client is going to notify its observers 
        //that an incoming call has been received through the `callClient:didReceiveIncomingCall:` method
    } else
    {
        //If the client is not running it is up to you to choose what to do.
        //You could store the notification received and make the SDK handle it 
        //when it has resumed or it has started for example.
    }
}
```

The Bandyer SDK expects the notification payload in the following format:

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