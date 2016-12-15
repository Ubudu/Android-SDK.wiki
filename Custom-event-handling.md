It is possible for the developer to implement a custom event handling. One might want to perform some custom actions before performing the event's actions to the user like displaying web page, opening deep link or Samsung wallet. Developer might also want to maybe pop some custom dialog to ask user for permission to perform action. There is a solution for such need in the `Ubudu SDK`. 

To turn on custom event handling the following methods can to be called:

	mBeaconManager.setEnableAutomaticUserNotificationSending(false)

or

	mGeofenceManager.setEnableAutomaticUserNotificationSending(false)

This will block automatic SDK notifications like status bar notifications when app is in the background or performing the action immediately when the app is in the foreground.

Then when any event is triggered first the `boolean shouldNotifyUserForEvent(UbuduEvent event)` method is called on the delegate object. In this method the developer must decide whether to allow notifying the user about event by returning `true` or block it by returning `false`. Returning `false` will cancel processing of the event.

When `true` is returned then SDK will call `void notifyUserForEvent(UbuduEvent event)` in which developer should notify user for event in his/her own custom way. The application may react however it wants to this event.  If the normal processing is desired, one of the following UbuduSDK methods can be called:

```
  /**
   * displayWebPage: will start an activity to fetch the web page display it.
   * openSamsungWallet: will forward the samsungWalletURL to the Samsung
   * Wallet application (if available).
   * 
   * When a manager of the UbuduSDK has
   * automaticUserNotificationSendingIsEnabled set to true, and the
   * application is active, then the manager calls directly those
   * methods instead of sending user notifications.
   */
  public void displayWebPage(URL webPageURL);
  public void displayWebPage(String webPageURL);
  public void openSamsungWallet(java.net.URL samsungWalletURL);
  public void openSamsungWallet(String samsungWalletURL);
```

If after some custom processing the developer wants the application to perform default actions defined in the Ubudu Manager website, the SDK can do it in the default way. The following method can be called to do it:

    mBeaconManager.executeDefaultActionsForEvent(event);    // event is an UbuduEvent

This method immediately executes the actions (e.g. pop default WebView with the web page pointed by the web url of the event's rule) and post proper analytic logs to the Ubudu Manager server (`notify_user` and `open_notif`). After calling this the rule handling is over.

On the other hand, if the developer does not want to execute default actions but does everything in a custom way, the following method call should be called if the app's custom logic results in user opening/reading/consuming the event's content. This is mandatory to keep Ubudu application's analytics consistent:

    mBeaconManager.defaultActionsCustomExecutedForEvent(event);    // event is an UbuduEvent
	
This method posts `open_notif` type of analytic log meaning that the notification has been really opened by the user.

If there is a need to delay notifying the user about an event (e.g. wait for the user to accept the action etc.) then an extended delegate interface must be implemented:

	com.ududu.sdk.UbuduDelayedCustomEventHandlingAreaDelegate extends UbuduAreaDelegate
	
This delegate interface provides an additional method:

    /**
     * @param event    event
     * @param callback callback object to notify the SDK that the user should be notified about the event.
     */
    void shouldNotifyUserForEvent(UbuduEvent event, UbuduAreaDelegateNotifyUserForEventCallback callback);

When user implements the `UbuduDelayedCustomEventHandlingAreaDelegate` instead of the default `UbuduAreaDelegate` the SDK will always call 

    void shouldNotifyUserForEvent(UbuduEvent event, UbuduAreaDelegateNotifyUserForEventCallback callback) 

before calling 

    void notifyUserForEvent(UbuduEvent event)

which will happen only after calling the

    UbuduAreaDelegateNotifyUserForEventCallback callback#shouldNotifyUser(boolean shouldNotify)

callback method.

### Handling the event after app is killed or device is rebooted

By default, the `UbuduService` is automatically restarted after 30 seconds from the moment in which the app has been killed by the user or by the system. It also starts after reboot. The `UbuduService` auto restart can be blocked by calling `setAutomaticServiceRestart(false)` on the `UbuduBeaconManager` or `UbuduGeofenceManager` instance.

If `UbuduService` is allowed to auto restart itself when the app is not running and at the same time the automatic user notification sending is blocked (with `setEnableAutomaticUserNotificationSending(false)`) the incoming proximity/geofence events have to be passed somehow to the delegate for custom processing. When `UbuduService` is restarted an Intent with action `ACTION_SERVICE_RESTARTED` is broadcasted. This intent is meant to be used by the mobile app to recreate the UbuduAreaDelegate implementation for custom handling the incoming events.
To use this the following receiver has to be declared in the app's manifest:

```
<receiver android:name=".util.UbuduRestartServiceReceiver" >
    <intent-filter>
        <action android:name="com.ubudu.sdk.service.UbuduService.action.ACTION_SERVICE_RESTARTED" />
    </intent-filter>
</receiver>
```

The simple implementation of the receiver can be the following:

```
package com.ubudu.sample_app.util;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

import com.ubudu.sdk.UbuduBeaconManager;
import com.ubudu.sdk.UbuduEvent;
import com.ubudu.sdk.UbuduSDK;

public class UbuduServiceRestartedReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        // get UbuduSDK shared instance
        UbuduSDK mSDK = UbuduSDK.getSharedInstance(context);
        // get UbuduBeaconManager or UbuduGeofenceManager instance. Depends on what is needed. It can be both if the app works with beacons and geofences at the same time.
        UbuduBeaconManager mBeaconManager = mSDK.getBeaconManager();
        // create new UbuduAreaDelegate implementation instance
        MyAreaDelegateImplementation mAreaDelegate = new MyAreaDelegateImplementation();
        // set UbuduAreaDelegate
        mBeaconManager.setAreaDelegate(mAreaDelegate);
    }
}
```

Once the UbuduAreaDelegate implementation is recreated and set in the UbuduBeaconManager/UbuduGeofenceManager instance all the events will be processed normally despite the fact that no Activity of the app is active.