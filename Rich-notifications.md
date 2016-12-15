### Introduction
Below there is a comparison between regular notifications, that have been used in Android so far, and new Rich Notifications available in Android Ubudu Contextual Interactions SDK from version 2.4.0.

<img src="https://github.com/Ubudu/Android-SDK/blob/master/wiki_images/regular_notif.png" alt="Drawing" width="250"/> <img src="https://github.com/Ubudu/Android-SDK/blob/master/wiki_images/rich_notif2.png" alt="Drawing" width="250"/>

Moreover the new rich notifications use Android priority feature that allows them to pop up from the top of the screen to draw user attention. After few seconds the notification disappear automatically and is available in the status bar.

<img src="https://github.com/Ubudu/Android-SDK/blob/master/wiki_images/rich_notif1.png" alt="Drawing" width="250"/>

### Configuring contextual interaction rule for rich notification
Rich notification is configured using the contextual interaction rule's payload which is editable under the `Actions` tab in the `Triggering rules & actions` section of the beacon/geofence configuration. 

The payload for rich notification is the following:

```
{
  "alertTitle": "Ubudu Rich Notification",
  "alertBody": "Hello, checkout new Android rich notifications.",
  "bigIconUrl": "http://www.ubudu.com/assets/img/ubudu/annexes/xMALL.png.pagespeed.ic.DiPWJgzcj3.jpg",
  "androidNotificationActions": [
    {
      "actionIdentifier": "ACTION_WEBSITE",
      "actionTitle": "Visit website"
    },
    {
      "actionIdentifier": "ACTION_CLOSE",
      "actionTitle": "Dismiss"
    }
  ]
}
```

`"bigIconUrl"` field contains URL to the image to be displayed in the notification. When the rule is triggered the mobile SDK will try to fetch the image using the given URL and put it into notification. If the image could not be downloaded (e.g. because of no network connection) then notification will be built and displayed without the image.

`"androidNotificationActions"` array contains action objects visible as buttons in the rich notification. You can define as many actions you want but in most cases Android will probably display only up to 3 buttons. Upon clicking on the action button under the notification the following delegate method is called on the app's side:

```
/**
 *
 * Called when a custom action button is clicked on the status bar notification
 *
 * @param event contextual event
 * @param actionIdentifier identifier of the custom action defined for this rule
 */
void notificationCustomActionCalled(UbuduEvent event, String actionIdentifier);
```

Developer can distinguish actions using `actionIdentifier` variable. `event` object allows to check all necessary details related to the triggered interaction.

### Handling action after the app has been killed
When the app gets killed by the user or system the unused background notifications remain in the Android status bar and keep being available for user to interact. To be able to handle the notification custom action in such case the app must register a broadcast receiver in its manifest file. Here is an example:

```
<receiver android:name=".util.UbuduServiceRestartedWithEventReceiver" >
    <intent-filter>
        <action android:name="com.ubudu.sdk.service.UbuduService.action.ACTION_SERVICE_RESTARTED_WITH_EVENT" />
    </intent-filter>
</receiver>
```

An example of very basic implementation of the `.util.UbuduServiceRestartedWithEventReceiver` class can be as follows:

```
package com.ubudu.sample_app.util;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

import com.ubudu.sdk.UbuduBeaconManager;
import com.ubudu.sdk.UbuduEvent;
import com.ubudu.sdk.UbuduSDK;

public class UbuduServiceRestartedWithEventReceiver extends BroadcastReceiver {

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
        // retrieve the UbuduEvent and action identifier from the intent
        UbuduEvent event = intent.getParcelableExtra("event");
        String customActionIdentifier = intent.getStringExtra("customActionIdentifier");
        // call proper UbuduAreaDelegate method to handle the event
        mAreaDelegate.notificationActionTriggeredForEvent(event, customActionIdentifier);
    }
}
```