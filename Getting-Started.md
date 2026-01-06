# WSDOT Android App (Kotlin) Wiki

The WSDOT mobile app contains traffic and travel info for the state of Washington. It includes statewide traffic cameras, travel alerts, mountain pass reports, ferry schedules and bulletins, Vessel Watch, and northbound Canadian border wait times. It is published on [Google Play](https://play.google.com/store/apps/details?id=gov.wa.wsdot.android.wsdot&hl=en_US&gl=US) using the [Developer Console](https://play.google.com/console).

The app is written in Kotlin using the latest version of Android Studio. We use [Gradle](https://gradle.org/) to manage our dependencies. These libraries are listed in the `build.gradle` file in the project. 

## Getting Started

- Make sure you have the latest version of [Android Studio](https://developer.android.com/studio?gclsrc=aw.ds&gad_source=1&gbraid=0AAAAAC-IOZk2-vrZWFdo1KmtoCIWSAjsF) installed. 
- Add [Firebase Console](https://firebase.google.com) `Google-Services.json` file to the app folder of the project. ⚠️ DO NOT COMMIT THIS FILE. 
- Add a Google Maps API key to the manifest file. This key can be found in the `Google-Services.json`.
- You will also need a copy of a WSDOT API Key, as well as an ad unit ID (for advertising). These keys will go into the `ApiKeys.kt` file. ⚠️ DO NOT COMMIT THIS FILE.