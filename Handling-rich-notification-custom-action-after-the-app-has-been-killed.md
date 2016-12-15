After the app gets killed by the user or system the unused background notifications remain in the Android status bar and keep being available for user to interact. To be able to handle the rich notification custom action in such case the app must register a broadcast receiver in its manifest file. Here is an example:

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