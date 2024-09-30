NCLocationManager class is used for downloading and working with location.
You can look [this tutorial](https://github.com/Navigine/Indoor-Navigation-iOS-Mobile-SDK-2.0/wiki/Location-Manager-tutorial) to learn more about using this class.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addLocationListener
```Objective-C
- (void)addLocationListener:(nullable id<NCLocationListener>)listener;
```

Function is used for adding [[NCLocationListener|Class-NCLocationListener]] class element which will notify about newly downloaded and set location.

##### Parameters
 * `listener` — [[NCLocationListener|Class-NCLocationListener]] class element.

### Function removeLocationListener
```Objective-C
- (void)removeLocationListener:(nullable id<NCLocationListener>)listener;
```

Function is used for removing previously added [[NCLocationListener|Class-NCLocationListener]] class element.

##### Parameters
 * `listener` — [[NCLocationListener|Class-NCLocationListener]] class element.

### Function setLocationId
```Objective-C
- (void)setLocationId:(int32_t)locationId;
```

Function is used for setting current location, which will be downloaded from server or from storage, if it was downloaded before.

##### Parameters
 * `locationId ` — id of [[NCLocation|Class-NCLocation]] class element, which could be took from [[NCLocationInfo|Class-NCLocationInfo]].

### Function getLocationId
```Objective-C
- (int32_t)getLocationId;
```

Function is used for getting current location id.

##### Return value
Id of current set location.
