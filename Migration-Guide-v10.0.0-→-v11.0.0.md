This document is meant to help you migrate your android mobile application to Trusona-mobile-sdk-android v11.0.0 by walking you trough the changes that this version provides.

# Before You Start

## Upgrade to the 11.0.0 version

Before you start the upgrade, make sure to upgrade to the 11.0.0 version. This will make sure that you are building against the most recent Trusona Android SDK available.

# Review existing implementation

## Remove deprecated functionality

With the 11.0.0 version, some methods related to the Trusonafication handling were deprecated and developers need to update their implementation accordingly. The deprecated methods are:

```java
@Deprecated
  public Disposable monitorForPendingTrusonafication(@NonNull TrusonaficationHandler trusonaficationHandler)

@Deprecated
  public void stopPendingTrusonaficationsMonitor()

@Deprecated
  public Disposable handleTrusonafication(@NonNull TrusonaficationHandler trusonaficationHandler)
```

Also the interface `TrusonaficationHandler` is deprecated as well, including the new `TrusonaficationUICustomizations` as the new mechanism for UI customizations.

# Include new Implementation

## Trusonafication handling updates

The version 11.0.0 of the Trusona android SDK now uses [The Activity Result Mechanism](https://developer.android.com/training/basics/intents/result) to process a Trusonafication, internally `TrusonaficationActivity` is called, which implements the functionality for `User Presence`, `Scanning Driver's Licenses` based on the given configuration.
At the end of the process, `setResult()` will be called from the `TrusonaficationActivity`.
If you want to make sure your application will receive the result, you’d have to implement the method called `onActivityResult` in the activity which interacts directly with the SDK. 

## Customizations updates

If you wish to enable UI customizations for your Trusonafication handling process, the 11.0.0 version provides a new interface called `TrusonaficationUICustomizations` to achieve that purpose. see [customizing-the-ui](https://github.com/trusona/trusona-mobile-sdk-android#customizing-the-ui) for more details.

## Update exiting implementation

| Old Method                       | New Method                             |
|----------------------------------|----------------------------------------|
| monitorForPendingTrusonafication | startTrusonaficationActivityForPolling |
| handleTrusonafication            | pollFromCurrentActivity                |
|                                  | startTrusonaficationActivity           |

In order to replace the old `monitorForPendingTrusonafication` method, this version SDK includes a new method called `startTrusonaficationActivityForPolling` which receives an instance of `AppCompatActivity` in charge to start the activity for result. 

Aditionally, this version of the SDK provides multiple options for processing a single Trusonafication, so you might need to replace the old `handleTrusonafication` with `pollFromCurrentActivity` for scenarios where you want to start polling for the most recent Trusonafication available. On the other hand, use `startTrusonaficationActivity` for scenarios where you already know the Trusonafication that needs to be processed. 

See [Processing a single trusonafication](https://github.com/trusona/trusona-mobile-sdk-android#processing-a-single-trusonafication) for more details.



