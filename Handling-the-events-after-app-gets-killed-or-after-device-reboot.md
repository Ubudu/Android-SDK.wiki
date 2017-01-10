By default, the `UbuduService` is automatically restarted after 30 seconds from the moment in which the app has been killed by the user or by the system. It also starts after reboot. The `UbuduService` auto restart can be blocked by calling `setAutomaticServiceRestart(false)` on the `UbuduBeaconManager` or `UbuduGeofenceManager` instance.

Restart delay can be customized by using `setRestartDelay(int delayMillis)` method available on the `com.ubudu.sdk.UbuduSDK` object.

If `UbuduService` is allowed to auto restart itself and at the same time the automatic user notification sending is blocked (with `setEnableAutomaticUserNotificationSending(false)`) the incoming proximity/geofence events have to be passed somehow to the delegate for custom processing. When `UbuduService` is restarted an Intent with action `ACTION_SERVICE_RESTARTED` is broadcasted. This intent is meant to be used by the mobile app to recreate the UbuduAreaDelegate implementation for custom handling the incoming events.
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