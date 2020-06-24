This document is meant to help you migrate your android mobile application to Trusona-mobile-sdk-android v11.0.0 by walking you through the improvements that this version provides.

# Before You Start

## Upgrade to the `11.0.0` version

Before you start the upgrade, make sure to upgrade to the `10.0.0` version. This will make sure that you are building against the most recent Trusona Android SDK available.

# Review existing implementation

## Remove deprecated functionality

The following methods related to the Trusonafication handling have been deprecated:

- `monitorForPendingTrusonafication(trusonaficationHandler)` which can be replaced by using the `startTrusonaficationActivityForPolling` which receives an instance of `AppCompatActivity` in charge to start the activity for result. 

- `stopPendingTrusonaficationsMonitor()` which is no longer needed. See [Polling for an IN_PROGRESS Trusonafication](https://github.com/trusona/trusona-mobile-sdk-android/tree/master#monitoring-for-an-in_progress-trusonafication) for more details.

- `handleTrusonafication(trusonaficationHandler)` which can now be replaced by:
  - using `pollFromCurrentActivity` for scenarios where you want to start polling for the most recent Trusonafication available
  - using `startTrusonaficationActivity` for scenarios where you already know the Trusonafication that needs to be processed. 

The following interface related to the Trusonafication UI has been deprecated:

- `TrusonaficationHandler` which can now be replaced by the `TrusonaficationUICustomizations` interface which is the new mechanism for UI customizations.  See [Customizing the UI](https://github.com/trusona/trusona-mobile-sdk-android#customizing-the-ui) for more details.

# Include new Implementation

## Trusonafication handling updates

The version `11.0.0` of the Trusona android SDK now uses [The Activity Result Mechanism](https://developer.android.com/training/basics/intents/result) to process a Trusonafication. 

Internally the `TrusonaficationActivity` is called, which implements the functionality for `User Presence` and `Scanning Driver's Licenses` based on the given configuration. 

At the end of the process, `setResult()` will be called from the `TrusonaficationActivity`. To ensure your application will receive the result, you need to implement the `onActivityResult` method in the activity which interacts directly with the SDK. 

See [Processing a single trusonafication](https://github.com/trusona/trusona-mobile-sdk-android#processing-a-single-trusonafication) for more details.