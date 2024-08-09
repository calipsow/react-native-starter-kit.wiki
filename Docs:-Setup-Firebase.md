# Setup Firebase

Follow these instructions to setup you firebase backend for your applications.


## 1. Firebase Analytics

### Set Up Custom Events (Optional)

Besides automatic event tracking, Firebase Analytics allows you to track custom events.

Define and code the events you want to track within your app. For example, track button clicks or user preferences.

### Integration

Run your application and perform some actions to generate analytics data.

Check back in the Firebase console under the Analytics dashboard to see if the data is being reported correctly.

### Explore Analytics Data

Use the Firebase Analytics dashboard to explore user behavior and gain insights into app usage.

Utilize features like audience segmentation, funnel analysis, and event tracking to optimize your app's performance and user experience.

For more details on utilizing Firebase Analytics to its full potential, visit the official [Firebase Analytics Documentation](https://firebase.google.com/docs/analytics).

### Additional Tips

Regularly review your analytics settings and data to adapt to new user trends.

Use the insights from analytics to tailor your app’s features and marketing strategies.

## 2. Firebase Authentication

Follow these steps to set up Firebase Authentication in your existing Firebase project:

### Sign in to Firebase Console

Navigate to the [Firebase Console](https://console.firebase.google.com/).

Select your existing project from the list of projects.

### Add Firebase Authentication to Your Project

In the Firebase console, click on the `Authentication` section in the left panel under `Build`.

Click `Get started`.

### Choose Authentication Providers

**Enable Email/Password to get started**.

(info): Firebase Authentication supports various providers such as Email/Password, Google, Facebook, Twitter, GitHub, etc. Shipnative uses Email/Password

(info): For some providers you need by toggling to configuring the necessary API keys and secrets that you receive from those services.

### Configure Authentication Settings

**Set login method preferences to sign in with email and password.**

(optional): Configure additional settings such as password reset policies and email verification templates.

### Security

(info): Use Firebase Rules and custom claims to secure your application by restricting what authenticated users are allowed to do.

(info): Regularly review and update your security rules in response to how your app evolves.

### Monitoring Authentication

(info): Use the Firebase console to monitor authentication activities and troubleshoot issues.

The shipnative app comes with an fully implemented auth workflow see more about it in [Authentication Workflow](/documentations/authentication-workflow/Authentication_Workflow.md).
For further details about Auth, visit the official [Firebase Authentication Documentation](https://firebase.google.com/docs/auth).

### Additional Tips

Continuously update and monitor your authentication methods to ensure data safety.

Consider integrating advanced features such as Multi-Factor Authentication (MFA) for enhanced security.

## 3. Firebase Functions

Firebase Functions, part of Firebase's suite of cloud services and backed by Google Cloud Platform, allow developers to run backend code in response to events triggered by Firebase features and HTTPS requests. This guide provides a comprehensive overview of setting up Firebase Functions, deploying them, considerations for using Google Cloud Platform, and exploring alternatives.

### Part 1: Setting Up Firebase Functions

#### Install Firebase CLI

Firebase CLI (Command Line Interface) is essential for managing Firebase services from your local machine:

```bash
npm install -g firebase-tools
```

#### Login to Firebase CLI

Navigate to the project directory `firebase-functions` and log in to Firebase through the CLI:

```bash
firebase login
```

### Part 2: Developing Firebase Functions

1. **Code Your Custom Functions**: Inside the `firebase-functions/functions` directory, modify `index.js` to create your function. Firebase supports JavaScript and TypeScript for writing functions.

2. **Local Testing**: Test your functions locally using the Firebase emulator:

```bash
firebase emulators:start
```

### Part 3: Deploying to Firebase Functions

Inside of `firebase-functions` folder you can deploy your functions to Firebase with:

```bash
firebase deploy --only functions
```

This command deploys all functions defined in your `firebase-functions/functions/index.js` file.

### Part 4: Google Cloud Platform Considerations

**Billing**: Firebase Functions run on Google Cloud Platform, which requires a Blaze Plan for outbound network calls. Ensure you have a billing account set up.

**Resource Allocation**: Functions are allocated CPU and memory based on the plan. Monitoring and adjusting these can optimize costs and performance.

**Security and Permissions**: Configure the function's runtime environment and permissions in the Firebase Console under the Cloud Functions section.

### Part 5: Alternatives and Benefits

#### Server-Based Alternatives

**Dedicated Servers**: Manage your infrastructure or use providers like AWS EC2 or DigitalOcean for full control over the environment.

**Container Services**: Use Docker with services like Kubernetes or AWS ECS for scalable containerized applications.

### Benefits of Firebase Functions Over Servers

**Scalability**: Automatically scales based on demand without managing server infrastructure.

**Integrated Ecosystem**: Seamlessly integrates with other Firebase and Google Cloud services.

**Cost-Effective**: Pay only for the resources you use during the function execution.

**Serverless Architecture**: Reduces the complexity of software deployments and server management.


## 4. Firebase Storage

Follow these steps to set up Firebase Storage in your existing Firebase project.
Note that you must be on a "pay as you go plan" (Blaze plan) to utilize Firebase Storage with higher limits and capabilities over 500MB.

### Sign in to Firebase Console

Navigate to the [Firebase Console](https://console.firebase.google.com/).

Select your existing project from the list of projects.

### Upgrade to Blaze Plan

**The Blaze Plan is free you only pay if your service exceeded some the firebase limits**

Firebase Storage requires the Blaze Plan for higher usage limits and extended features.

Go to the billing section by selecting `Billing` in the sidebar.

Choose the `Upgrade` option and select the Blaze Plan. Follow the instructions to upgrade.

(tip): you can enable stops and notifications if you reach a specific usage level or price limit

### Add Firebase Storage to Your Project

In the Firebase console, click on the `Storage` section in the left panel under `Build`.

Click `Get started` with Firebase Storage.

Follow the setup flow which includes setting your storage security rules.

### Configure Security Rules for Storage

Firebase Storage comes with default security rules which you might need to modify according to your app’s needs.
Example of a basic rule for authenticated access only:

```
service firebase.storage {
    match /b/{bucket}/o {
      match /{allPaths=**} {
        allow read, write: if request.auth != null;
      }
    }
  }
```

Confirm your security settings and proceed.

### Monitor Usage and Optimize Costs

Keep track of your storage usage and bandwidth through the Firebase console.

Optimize file storage and transfers to manage costs, especially if your application handles large amounts of data.

For detailed documentation and best practices, refer to the official [Firebase Storage Documentation](https://firebase.google.com/docs/storage).

### Additional Tips

Regularly update your security rules to protect data.

The storage bucket is for free until 500MB of data.

Ensure uploaded images are small as possible. Use our boilerplate hooks `src/hooks/firebase` they compromise images and esure security and integrity.

Hooks for delete images from the bucket and more are ready to use. See more in [firebase fuctions](/documentations/hooks/Firebase_Hooks.md).

## 5. Firestore DB

Follow these steps to set up Firestore in your existing Firebase project:

### Add Firestore to Your Project

In the Firebase console, click on the `Firestore Database` option in the left panel under `Build`.

Click `Create database`.

### Configure Security Rules for Firestore

**Select security mode `Production mode`: Requires authentication and custom rules for access.**

Go to Rules and edit the rule set it to:

```
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{documents=**} {
      allow create, read, write, delete: if request.auth != null;
    }
  }
}
```

Click `Next` to configure your database location.

### Set Your Database Location

Choose a location that is closest to your users to minimize latency.

Confirm the location and finalize the database creation.

### Start Using Firestore

Once your Firestore database is created, you can begin adding data to your database.

Use the Firebase SDK in your application to add, retrieve, update, and delete data.

### Monitor Database Usage and Optimize

Monitor your database usage from the Firebase console.

Regularly check your usage and optimize queries to manage costs effectively.

For further details and best practices, visit the official [Firebase Documentation](https://firebase.google.com/docs/firestore).

### Additional Tips

Always ensure your security rules are updated and tested to protect user data.