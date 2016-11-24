When it is determined that an area entry or exit is valid, the delegate is informed with this method:

```java
  /**
   * This message is sent to the delegate when the rule antecedant are
   * all fullfilled after the server notification has been sent, and
   * before the actions are taken.  It is possible no action will be taken
   * (either because there's none, or because of other constraints
   * preventing them to be taken).
   * The event.notification is not set yet.
   */
  public void ruleFiredForEvent(UbuduEvent event);
```
When a rule is fired that is configured to display a web page
or open a Samsung Wallet ticket, the action is performed if the
application is active, or a notification is posted if it is in the
background.
