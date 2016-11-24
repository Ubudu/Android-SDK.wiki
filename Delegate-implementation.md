The application may implement a delegate object to intercept the processing and notifications upon area entered or exited events.

There is one delegate interface:

    UbuduAreaDelegate             UbuduAreaManager

An `UbuduAreaDelegate` can be configured with the

    com.ubudu.sdk.UbuduAreaManager#setAreaDelegate

method, for all the managers. Then this delegate will receive generic `com.ubudu.sdk.UbuduArea` classes which can be casted to `UbuduBeaconRegion` or `UbuduGeofence`.