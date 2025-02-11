Starting from 4.2.0 version, the SDK allows host applications to change which buttons will appear in the call UI during a call.

# Table of contents

- [Overview](#overview)
- [Buttons provider](#buttons-provider)

# Overview

The Kaleyra video SDK now allows host app to decide which buttons should appear in the call interface. This allows you to add, remove or change the order of the buttons in the call bottom sheet. This feature will also allow you to add custom buttons to the bottom sheet appearing alongside with SDK supplied buttons.
This is an opt-in feature, if you opt-out for this feature the SDK will present the required buttons needed to support a voice or a video call, as it did in previous versions.

# Buttons provider

The buttons provider is a custom supplied function provided to the [CallViewController][callviewcontroller-doc] object handling the user interface for a call. This function is the customisation point your app can use to change or update the buttons presented by the [CallViewController][callviewcontroller-doc]

[callviewcontroller-doc]: https://kaleyravideo.github.io/VideoiOSSDK/KaleyraVideoSDK/4.2.0/documentation/kaleyravideosdk/callviewcontroller