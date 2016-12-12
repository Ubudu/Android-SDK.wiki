By default the SDK checks for regions update once per 60 minutes. This can be customised by using the following methods available in the `com.ubudu.sdk.UbuduSDK` API:

```
   /**
     * The next time we may normally fetch the areas from the ubudu API server.
     *
     * @return next fetching time
     */
    public Date nextFetchTime() {
        return implementationInstance.nextFetchTime();
    }

    /**
     * Set the next time we may normally fetch the areas from the ubudu API server.
     *
     * @param time next fetching time
     */
    public void setNextFetchTime(Date time) {
        implementationInstance.setNextFetchTime(time);
    }


    /**
     * @return period between fetching rules in seconds (default: 3600s)
     */
    public int fetchPeriodSeconds() {
        return implementationInstance.fetchPeriodSeconds();
    }

    /**
     * Set period between fetching rules in seconds
     *
     * @param aPeriod period in seconds
     */
    public void setFetchPeriodSeconds(int aPeriod) {
        implementationInstance.setFetchPeriodSeconds(aPeriod);
    }

    /**
     * method to force fetch areas
     */
    public void fetchAreas() {
        implementationInstance.fetchAreas();
    }
```