It is possible for the developer to implement a custom event handling. One might want to perform some custom actions before performing the event's actions to the user like displaying web page, opening deep link or samsung wallet. Developer might also want to maybe pop some custom dialog to ask user for permission to perform action. There is a solution for such need in the `Ubudu SDK`. 

To turn on custom event handling the following methods can to be called:

	mBeaconManager.setEnableAutomaticUserNotificationSending(false)

or

	mGeofenceManager.setEnableAutomaticUserNotificationSending(false)

This will block automatic SDK notifications like status bar notifications when app is in the background or performing the action immediately when the app is in the foreground.

Then when any event is triggered first the `boolean shouldNotifyUserForEvent(UbuduEvent event)` method is called on the delegate object. In this method the developer must decide whether to allow notifying the user about event by returning `true` or block it by returning `false`. Returning `false` will cancel processing of the event.

When `true` is returned then SDK will call `void notifyUserForEvent(UbuduEvent event)` in which developer should notify user for event in his/her own custom way. The application may react however it wants to this event.  If the normal processing is wanted, it can call one of the UbuduSDK methods:

```java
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

When event actions should be eventually performed one of the following methods has to be to called:

	com.ubudu.sdk.UbuduAreaManager#executeDefaultActionsForEvent(UbuduEvent event)
	
or
	
	com.ubudu.sdk.UbuduAreaManager#defaultActionsCustomExecutedForEvent(UbuduEvent event)
	
The first method will immediately execute the actions (e.g. pop the default WebView with the web page pointed by the web url of the event's rule) and post proper statistic log to the back office (manager platform). The second method will not execute actions but just post proper statistics logs assuming presenting the actions to the user were handled on the app's side.

If there is a need to delay notifying to the user about event (e.g. wait for the user to accept the action etc) then an extended delegate interface must be implemented:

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