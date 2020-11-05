NCZoneManager class is used for notifying about entering or leaving zones.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addZoneListener
```Objective-C
- (void)addZoneListener:(nullable id<NCZoneListener>)listener;
```

Function is used for adding [[NCZoneListener|Class-NCZoneListener]] class element which will notify about entering or leaving zones.

##### Parameters
 * `listener` — [[NCZoneListener|Class-NCZoneListener]] class element.

### Function removeZoneListener
```Objective-C
- (void)removeZoneListener:(nullable id<NCZoneListener>)listener;
```

Function is used for removing previously added [[NCZoneListener|Class-NCZoneListener]] class element.

##### Parameters
 * `listener` — [[NCZoneListener|Class-NCZoneListener]] class element.
