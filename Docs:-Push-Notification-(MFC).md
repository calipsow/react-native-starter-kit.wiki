# Push Notifications

Push notifications are vital for mobile apps to keep users engaged by providing timely updates and essential information directly to their devices.

This guide will walk you through setting up push notifications in a React Native application using Firebase Cloud Messaging (FCM) for both iOS and Android platforms.

### Configure FCM in Firebase Console

1. Navigate to the "Cloud Messaging" tab in your Firebase project settings.

2. Securely store the server key and sender ID for Android.

3. For iOS, upload the APNs authentication key under the "Cloud Messaging" tab. This key can be generated in the Apple Developer Member Center.

---

### Add Firebase FCM Configurations to the project

**For Android**:

Ensure `google-services.json` is correctly placed.

**For iOS**:

Ensure your app's capabilities include Push Notifications and Background Modes → Remote notifications.

### Requesting Permissions

Firebase messaging requires explicit permission to receive notifications on iOS. Request this permission within your React Native application:

```javascript
async function requestUserPermission(accountCtx) {
  const authStatus = await messaging().requestPermission();
  const enabled =
    authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
    authStatus === messaging.AuthorizationStatus.PROVISIONAL;

  if (enabled && accountCtx && accountCtx?.uid) {
    await messaging().registerDeviceForRemoteMessages();
    const token = await messaging().getToken();

    // setup document structure for firestore
    Push_Notification_Token.token = token;
    Push_Notification_Token.created_at = new Date(new Date().getTime());
    Push_Notification_Token.device_type = Platform.OS;
    Push_Notification_Token.uid = accountCtx.uid;
    Push_Notification_Token.user_role = "user";
    Push_Notification_Token.username = accountCtx.username;

    // store the push notification token in the database
    await writeDocument(
      "Notification_Tokens",
      accountCtx.uid,
      Push_Notification_Token
    );
  }
  return enabled;
}
```

### Push Notification Hook

The **[`usePushNotification`](/frontend/src/hooks/notifications/use-push-notification.js)** hook is designed to manage push notifications in a React Native application using Firebase Cloud Messaging (FCM). This hook handles the receipt of notifications, user permissions, and responding to notification interactions by utilizing modals and navigation.

1. Functionalities

Requests and checks notification permissions.

Listens for incoming push notifications.

Parses notification data and responds to user interaction with modal confirmations.

Navigates to relevant screens based on the notification data.

2. Dependencies

`messaging` from `@react-native-firebase/messaging`: Manages the Firebase messaging functionalities.

`requestUserPermission`: A custom function to request notification permissions from the user.

`AccountContext`: React context that holds the user's account information.

`ModalContext`: React context for managing modals.

`useToastNotify`: A custom hook for displaying toast notifications.

3. Hook Setup and States

`enabled`: Tracks if the user has granted notification permissions.

`newNotificationArrived`: Boolean flag to track if a new notification has been received.

`lastNotification`: Stores the last received notification's data.

`data`: Stores parsed data from the notification's payload.

4. Effects and Logic

**Permission Handling**:

On mount, and whenever the account context changes, the hook checks if the user has granted notification permissions using the `requestUserPermission` function. This is dependent on the user's account context being loaded and having a valid `uid`.

**Notification Listener**:

The hook sets up a listener for Firebase messages using `messaging().onMessage`. It parses the incoming message data and sets it to the state, triggering actions based on the content.

**User Interaction**:

When a new notification arrives, the hook uses `showModalConfirmation` from `ModalContext` to show a modal dialog, prompting the user to navigate to a specific part of the app based on the notification data (e.g., an event or article page).

The navigation action is performed using `useNavigation` based on the user's response.

### Handling Background and Quit State Notifications

For notifications received when the app is in the background or terminated, use event handlers provided by Firebase:

```javascript
messaging().setBackgroundMessageHandler(async (remoteMessage) => {
  console.log("Message handled in the background!", remoteMessage);
});

messaging().onNotificationOpenedApp((remoteMessage) => {
  console.log(
    "Notification caused app to open from background state:",
    remoteMessage
  );
});

messaging()
  .getInitialNotification()
  .then((remoteMessage) => {
    if (remoteMessage) {
      console.log(
        "Notification caused app to open from quit state:",
        remoteMessage
      );
    }
  });
```

# Invoke push notifications

The custom React hook designed for applications that facilitates sending push notifications either to all app users or a single user through Firebase Functions. This documentation will provide an overview of the hook's functionality, its implementation, and usage.

The **[`useBroadcastPushNotification`](/frontend/src/hooks/notifications/use-send-notification.js)** hook simplifies sending push notifications in a React Native app by interfacing with Firebase Cloud Functions to send messages either to individual users or multicast messages to all users. This hook manages the state related to notification sending, including loading status, success status, and errors.

## Hook Functionality

- **`sendSingleNotification`**: Sends a notification to a single user. It requires specific user token and can include custom data and image URLs.
- **`broadcastNotification`**: Sends a notification to all app users. This function can broadcast messages with a common title, body, and optional image URL and data payload.
- **State Management**:
  - `loading`: Indicates whether a notification request is currently processing.
  - `succeed`: Indicates whether the last notification request was successful.
  - `error`: Stores any errors that occurred during the last notification request.

## Dependencies

- `@react-native-firebase/functions`: Utilized to call Firebase Functions from the app.

## Installation

Before using this hook, ensure `@react-native-firebase/functions` is installed and properly set up in your React Native project:

```bash
yarn add @react-native-firebase/functions
```

Ensure your Firebase functions are defined and deployed. From the **[`firebase-functions`](/firebase-functions/)** directory wich holds the backend functions.

## Usage

**You have to provide within your data sending through push notification the properties**

- **`targetScreen`**: a string with the screen name to define where the deeplink should route the user.
- **`params`**: an object with navigation params to apply to the navigation, if you have none use an empty object.

### Sending a Broadcast Notification

```javascript
const { broadcastNotification, loading, succeed, error } =
  useBroadcastPushNotification();

// Example usage:
broadcastNotification({
  title: "New Feature",
  body: "Check out our brand new features today!",
  imageUrl: "https://example.com/image.png",
  data: { targetScreen: "Home", params: {} },
});

if (loading) {
  console.log("Sending notification...");
}

if (succeed) {
  console.log("Notification sent successfully!");
}

if (error) {
  console.error("Error sending notification:", error);
}
```

### Sending a Single Notification

```javascript
const { sendSingleNotification, loading, succeed, error } =
  useBroadcastPushNotification();

// Example usage:
sendSingleNotification({
  token: "device_token",
  title: "Personalized Message",
  body: "Hello, this is a personalized message just for you!",
  imageUrl: "https://example.com/image.png",
  data: { targetScreen: "Home", params: {} },
  sendToUserUID: "user_uid",
});

if (loading) {
  console.log("Sending notification...");
}

if (succeed) {
  console.log("Notification sent successfully!");
}

if (error) {
  console.error("Error sending notification:", error);
}
```

## Error Handling

The hook includes robust error handling, which captures any errors from the Firebase functions and updates the `error` state. This allows for graceful degradation and user feedback in the UI.

## Conclusion

The `useBroadcastPushNotification` hook is a powerful tool for integrating push notification functionality in React Native applications. It handles the complexities of state management and interactions with Firebase Cloud Functions, providing a clean and easy-to-use interface for sending notifications.