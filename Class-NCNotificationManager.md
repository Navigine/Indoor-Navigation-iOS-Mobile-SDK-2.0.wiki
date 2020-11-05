NCNotificationManager class is used for notifying when you meet the beacon with some actions.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addNotificationListener
```Objective-C
- (void)addNotificationListener:(nullable id<NCNotificationListener>)listener;
```

Function is used for adding [[NCNotificationListener|Class-NCNotificationListener]] class element which will notify about meeting the beacons with some attached action.

##### Parameters
 * `listener` — [[NCNotificationListener|Class-NCNotificationListener]] class element.

### Function removeNotificationListener
```Objective-C
- (void)removeNotificationListener:(nullable id<NCNotificationListener>)listener;
```

Function is used for removing previously added [[NCNotificationListener|Class-NCNotificationListener]] class element.

##### Parameters
 * `listener` — [[NCNotificationListener|Class-NCNotificationListener]] class element.
