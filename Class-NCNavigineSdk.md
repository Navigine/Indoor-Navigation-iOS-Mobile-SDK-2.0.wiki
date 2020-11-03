Class NCNavigineSdk contains a list of static functions for initializing library, and list of functions for getting access to the managers, each of which will provide different opportunities for working with SDK.

## Public Methods

### Function setUserHash
```Objective-C
+ (void)setUserHash:(nonnull NSString *)userHash;
```

This function initialises the user hash value of NavigineSdk.

##### Parameters
 * `userHash` — user security key.

### Function setServer
```Objective-C
+ (void)setServer:(nonnull NSString *)server;
```

This function initialises the server value of NavigineSdk.

##### Parameters
 * `server` — server URL (in the format `http[s]://host[:port]`, e.g. `"https://api.navigine.com"`).

### Function getInstance
```Objective-C
+ (nullable NCNavigineSdk *)getInstance;
```

This function initializes Navigation library and returns NCNavigineSdk instance.

##### Return value
NCNavigineSdk instance, which could be used for getting managers.

### Function getLocationListManager
```Objective-C
- (nullable NCLocationListManager *)getLocationListManager;
```

This function returns the [[NCLocationListManager|Class-NCLocationListManager]] class instance.

##### Return value
NCLocationListManager instance, which could be used for working with the list of [[NCLocationInfos|Class-NCLocationInfo]].

### Function getLocationManager
```Objective-C
- (nullable NCLocationManager *)getLocationManager;
```

This function returns the [[NCLocationManager|Class-NCLocationManager]] class instance.

##### Return value
NCLocationManager instance, which could be used for working with the [[NCLocation|Class-NCLocation]].

### Function getNavigationManager
```Objective-C
- (nullable NCNavigationManager *)getNavigationManager:(nullable NCLocationManager *)locationManager;
```

This function returns the [[NCNavigationManager|Class-NCNavigationManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.


##### Return value
NCNavigationManager instance, which could be used for working with the [[NCPosition|Class-NCPosition]].

### Function getRouteManager
```Objective-C
- (nullable NCRouteManager *)getRouteManager:(nullable NCLocationManager *)locationManager
                           navigationManager:(nullable NCNavigationManager *)navigationManager;
```

This function returns the [[NCRouteManager|Class-NCRouteManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.
 * `navigationManager ` — [[NCNavigationManager|Class-NCNavigationManager]] class instance.

##### Return value
NCRouteManager instance, which could be used for working making routes, setting target points. (See [[NCRoutePath class|Class-NCRoutePath]]).

### Function getZoneManager
```Objective-C
- (nullable NCZoneManager *)getZoneManager:(nullable NCLocationManager *)locationManager
                         navigationManager:(nullable NCNavigationManager *)navigationManager;
```

This function returns the [[NCZoneManager|Class-NCZoneManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.
 * `navigationManager ` — [[NCNavigationManager|Class-NCNavigationManager]] class instance.

##### Return value
NCZoneManager instance, which could be used for working with zones and detecting enter and leave events. (See [[NCZone class|Class-NCZone]]).

### Function getNotificationManager
```Objective-C
- (nullable NCNotificationManager *)getNotificationManager:(nullable NCLocationManager *)locationManager;
```

This function returns the [[NCNotificationManager|Class-NCNotificationManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.

##### Return value
NCNotificationManager instance, which could be used for working with notifications when detecting beacons. (See [[NCNotification class|Class-NCNotification]]).

### Function getMeasurementManager
```Objective-C
- (nullable NCMeasurementManager *)getMeasurementManager;
```

This function returns the [[NCMeasurementManager|Class-NCMeasurementManager]] class instance.

##### Return value
NCMeasurementManager instance, which could be used for working with signals and sensors. (See [[NCSignalMeasurement|Class-NCSignalMeasurement]] and [[NCSensorMeasurement|Class-NCSensorMeasurement]] classes).

### Function getLocationEditManager
```Objective-C
- (nullable NCLocationEditManager *)getLocationEditManager:(nullable NCLocationManager *)locationManager;
```

This function returns the [[NCLocationEditManager|Class-NCLocationEditManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.

##### Return value
NCLocationEditManager instance, which could be used for modifying location and uploading changes to the server. (See [[NCLocation class|Class-NCLocation]]).

### Function getResourceManager
```Objective-C
- (nullable NCResourceManager *)getResourceManager:(nullable NCLocationManager *)locationManager;
```

This function returns the [[NCResourceManager|Class-NCResourceManager]] class instance.

##### Parameters
 * `locationManager ` — [[NCLocationManager|Class-NCLocationManager]] class instance.

##### Return value
NCResourceManager instance, which could be used for working with images, uploading user files and events, working with log files.

## Usage example

Do not forget to set your User Hash and server before getting the instance of NCNavigineSdk, so it would be correctly initialised!

```Objective-C
...

  NCNavigineSdk.setUserHash( /* Your User Hash*/ );
  NCNavigineSdk.setServer( /* Server Url */ );
  var mNavigineSdk = NCNavigineSdk.getInstance();
  
  var mLocationListManager = mNavigineSdk.getLocationListManager();
  var mLocationManager     = mNavigineSdk.getLocationManager();
  var mNavigationManager   = mNavigineSdk.getNavigationManager(mLocationManager);
  var mRouteManager        = mNavigineSdk.getRouteManager(mLocationManager, navigationManager: mNavigationManager);
  var mMeasurementManager  = mNavigineSdk.getMeasurementManager();
  var mResourceManager     = mNavigineSdk.getResourceManager(mLocationManager);

...
```