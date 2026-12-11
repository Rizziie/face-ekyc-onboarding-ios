# Notes on eKYC Customer Onboarding, built with iOS Swift

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

A iOS (Swift) starter for ekyc customer onboarding, built around the FaceOnLive SDK.

## Why this starter

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS), written in Swift
- Includes starter Swift source files for the app

## Setup

1. Download the SDK files from [Face-Recognition-SDK-iOS releases](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
4. Open the project in Xcode and run it on a test device.

Tip: Add a camera usage description to `Info.plist`, or the system will block the capture.

## Prerequisites

- Xcode, current stable release
- An iPhone with a front camera
- The FaceOnLive iOS framework from its release page

## Use case notes

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Files

```
face-ekyc-onboarding-ios/
├── README.md
├── .gitignore
├── App/ContentView.swift
├── App/CaptureModel.swift
└── App/Info.plist
```

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
