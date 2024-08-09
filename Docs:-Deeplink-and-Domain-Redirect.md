# Deeplink and Domain Setup

Associating a domain with a mobile application and setting up custom URL schemes for iOS and Android in a React Native environment involves several detailed steps.

This guide will walk you through the necessary configurations for both platforms, as well as adjustments needed for native modules in your React Native app.

## Associate your Domain

Setup Guide for your domains to associate apps with it.

### iOS - Associated Domains

**1. Apple Developer Account Config**

- Log in to your [Apple Developer Account](https://developer.apple.com/).
- Go to "Certificates, Identifiers & Profiles" and select your app identifier.
- Enable "Associated Domains" under the app capabilities.

**2. Xcode Configuration**:

- Open your project in Xcode.
- Select your target and go to the "Capabilities" tab.
- Toggle "Associated Domains" to on and add your domain in the format: `applinks:yourdomain.com`.

**3. Server/Domain Configuration**:

- Ensure your server hosts an Apple App Site Association (AASA) file at `https://yourdomain.com/.well-known/apple-app-site-association`.
- This file should not have any file extension and must be accessible via HTTPS without any redirects.

Example AASA file:

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "TEAMID.com.example.app",
        "paths": ["*"]
      }
    ]
  }
}
```

### Android - Digital Asset Links

**Google Play Console Config**

- Ensure your app is added to the Google Play Console.
- Link your app with the website by verifying the ownership through the Google Play Console.

**Asset Links File**

- Host a Digital Asset Links JSON file at `https://yourdomain.com/.well-known/assetlinks.json` route in your webserver or hosting provider.

Example asset links file:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": ["HASH"]
    }
  }
]
```

**Update Android Manifest**

- Add an intent filter in your **[`AndroidManifest.xml`](/frontend/android/app/src/main/AndroidManifest.xml)** to associate HTTP and HTTPS URLs with your app.

```xml
<activity>
  <intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="https" android:host="yourdomain.com" />
  </intent-filter>
</activity>
```

## Config Custom URL Schemes

### For iOS

**Xcode Config**

- Open your project in Xcode.
- Select your project target, go to the "Info" tab.
- Expand "URL Types" and click the "+" to add a new URL type.
- Enter your custom scheme (e.g., `app`) in "URL Schemes".

### For Android

**Android Manifest Config**


- Add an intent filter for your custom URL scheme in **[`AndroidManifest.xml`](/frontend/android/app/src/main/AndroidManifest.xml)**.

```xml
<activity>
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="app" />
  </intent-filter>
</activity>
```

## Implementation

This documentation outlines the implementation of deep linking in a React Native application, explaining what deep links are, their importance, and how they are integrated into the app.

## What are Deep Links?

Deep links are URLs that direct users to specific content within an app, bypassing the need to navigate through the app to find it. These links are especially useful in mobile apps for promotional campaigns, navigation from emails, social media posts, or other apps, providing a smooth user experience by directly leading the user to the desired content.

## Dynamic Route Rendering

Proper setup of logic-based route rendering is crucial for a seamless user experience and ensures that the app can handle deep links correctly. It involves setting up navigation routes that adjust based on the user's authentication status or other criteria, ensuring that users are directed appropriately within the app.

### See the App Logic-Based Routing

Here’s how the app's deep linking-friendly logic-based routing is implemented in **[`RootNavigation.js`](/frontend/src/modules/navigation/RootNavigation.js)** it covers if the firebase backend is not loaded, user is un-auth or user is auth.

## Deep Link Configuration

A deep link configuration object defines the URL prefixes and the mapping of these URLs to the navigation structure of the app. This configuration ensures that deep links correctly navigate to the specified screens within the app.
The config covers all app scenarios and is able to route the user properly through the screens.

[See the Deep Link config of this App](/frontend/src/constants/constants.js)

_You have to ensure that all screens on wich the deeplink can directed are defined within this object._

### Applying the Deep Link config

The deep link config is applied in to the Navigation Container in **[`Navigator.js`](/frontend/src/modules/navigation/Navigator.js)** to ensure that the app can handle incoming deep links appropriately.

---

_IMPORTANT: Only the screens defined in the configuration object are navigable through deep links. This ensures a targeted and user-friendly navigation experience based on URLs._

## Deep Link Resolver Hook

The **[`useDeepLinkResolver`](/frontend/src/hooks/linking/use-deep-link-resolver.js)** hook is designed to enhance navigation in React Native applications by handling deep links effectively. This hook integrates with the navigation system to ensure deep links direct users to the correct screens, even when the application was not initially open or the user was not authenticated at the time the deep link was activated.

## Overview

Deep links allow applications to open at specific screens by using a URL, which is particularly useful in marketing, notifications, and inter-app communication.
The **[`useDeepLinkResolver`](/frontend/src/hooks/linking/use-deep-link-resolver.js)** ensures that if a deep link is activated and the application cannot immediately navigate due to reasons like the user not being logged in or the application still loading, the deep link data is stored and processed as soon as the conditions allow.

## Implementation Details

**Dependencies**:

[`parse-deeplink`](/frontend/src/helpers/parse-deeplink.js): A utility to parse the incoming deep link URL into a route and parameters.

[`secure-storage`](/frontend/src/helpers/secure-storage.js): Potentially for securely storing sensitive deep link information, not used directly in the provided code snippet.

## Functional Description

**Initial Deep Link Handling**:

On receiving a deep link, the hook checks if the application context within the [`accountCtx`](/documentations/context-provider/Account_Context.md) state is ready and has an active session.

If the context in [`accountCtx`](/documentations/context-provider/Account_Context.md) is not ready **indicating that the app might be loading or the user isn't authenticated**, the deep link data is stored using `AsyncStorage` for later use.

**Stored Deep Link Resolution**:

Once the application is fully loaded and/or the user session is active, the hook attempts to navigate to the stored deep link.

It checks if the current screen matches the deep link target. If it does, it assumes that the user is already viewing the intended content and clears the stored data.

If not, it navigates to the appropriate screen using the parameters stored with the deep link.

**Navigation**:

Navigation commands are executed based on the deep link type, with specific logic handling various types of content such as events or articles.

Jump to the Hook: **[`useDeepLinkResolver`](/frontend/src/hooks/linking/use-deep-link-resolver.js)**