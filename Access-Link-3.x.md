Starting from 3.8.0 version the Kaleyra Video SDK allows performing calls using a call URL without authenticating with an access token. This is an opt-in feature and you are not required to use it. However, if you want to try the SDK or you want your customers to perform a call in a temporary session that lasts as long as the call you can opt-in for this feature.

In order to start a call with an access link you must:

- Configure the SDK as described [here](https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Getting-Started-3.x#sdk-configuration)
- Present the CallWindow or the CallViewController providing it a JoinURLIntent as described [here](https://github.com/KaleyraVideo/VideoiOSSDK/wiki/Call-from-URL-3.x#start-the-call)

An access link is just a join call URL. When you create calls using our REST APIs a set of join URLs are created for you, one for each participant. For more information take a look at our [REST API documentation](https://developers.kaleyra.io/reference/video-v2-room-post)