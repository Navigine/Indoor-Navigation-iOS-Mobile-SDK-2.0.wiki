NCLocationEditManager class is used for editing location's transmitters, committing changes to the server.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addLocationEditListener
```Objective-C
- (void)addLocationEditListener:(nullable id<NCLocationEditListener>)locationEditListener
```

Function is used for adding [[NCLocationEditListener|Class-NCLocationEditListener]] class element which will notify about editing status and commit status.

##### Parameters
 * `locationEditListener` — [[NCLocationEditListener|Class-NCLocationEditListener]] class element.

### Function removeLocationEditListener
```Objective-C
- (void)removeLocationEditListener:(nullable id<NCLocationEditListener>)locationEditListener;
```

Function is used for removing previously added [[NCLocationEditListener|Class-NCLocationEditListener]] class element.

##### Parameters
 * `locationEditListener` — [[NCLocationEditListener|Class-NCLocationEditListener]] class element.

### Function addBeacon
```Objective-C
- (void)addBeacon:(int32_t)subLocId
             uuid:(nonnull NSString *)uuid
            major:(int32_t)major
            minor:(int32_t)minor
            point:(nonnull NCPoint *)point
             name:(nonnull NSString *)name
            power:(int32_t)power;
```

Function is used for adding new beacon to the location.

##### Parameters
 * `subLocId` — id of the sublocation, where beacon should be added.
 * `uuid` — uuid value of the beacon.
 * `major` — major value of the beacon.
 * `minor` — minor value of the beacon.
 * `point` — position of the beacon on the map. (In metric coordinates)
 * `name` — name value of the beacon.
 * `power` — power value of the beacon.

### Function editBeacon
```Objective-C
- (void)editBeacon:(int32_t)subLocId
              uuid:(nonnull NSString *)uuid
             major:(int32_t)major
             minor:(int32_t)minor
             point:(nonnull NCPoint *)point
              name:(nonnull NSString *)name
             power:(int32_t)power;
```

Function is used for editing existing beacon on the sublocation. Major, minor and uuid are used for finding this beacon. User can edit only last three values.

##### Parameters
 * `subLocId` — id of the sublocation, where beacon should be added.
 * `uuid` — uuid value of the beacon.
 * `major` — major value of the beacon.
 * `minor` — minor value of the beacon.
 * `point` — position of the beacon on the map. (In metric coordinates)
 * `name` — name value of the beacon.
 * `power` — power value of the beacon.

### Function removeBeacon
```Objective-C
- (void)removeBeacon:(int32_t)subLocId
                uuid:(nonnull NSString *)uuid
               major:(int32_t)major
               minor:(int32_t)minor;
```

Function is used for removing existing beacon on the location.

##### Parameters
 * `subLocId` — id of the sublocation, where beacon should be added.
 * `uuid` — uuid value of the beacon.
 * `major` — major value of the beacon.
 * `minor` — minor value of the beacon.

### Function addEddystone
```Objective-C
- (void)addEddystone:(int32_t)subLocId
         namespaceId:(nonnull NSString *)namespaceId
          instanceId:(nonnull NSString *)instanceId
               point:(nonnull NCPoint *)point
                name:(nonnull NSString *)name
               power:(int32_t)power;
```

Function is used for adding eddystone to the location.

##### Parameters
 * `subLocId` — id of the sublocation, where eddystone should be added.
 * `namespaceId` — namespace id value of the eddystone.
 * `instanceId` — instance id value of the eddystone.
 * `point` — position of the eddystone on the map. (In metric coordinates)
 * `name` — name value of the eddystone.
 * `power` — power value of the eddystone.

### Function editEddystone
```Objective-C
- (void)editEddystone:(int32_t)subLocId
          namespaceId:(nonnull NSString *)namespaceId
           instanceId:(nonnull NSString *)instanceId
                point:(nonnull NCPoint *)point
                 name:(nonnull NSString *)name
                power:(int32_t)power;
```

Function is used for editing existing eddystone on the location. Namespace id and instance id are used for finding this eddystone. User can edit only last three values.

##### Parameters
 * `subLocId` — id of the sublocation, where eddystone should be added.
 * `namespaceId` — namespace id value of the eddystone.
 * `instanceId` — instance id value of the eddystone.
 * `point` — position of the eddystone on the map. (In metric coordinates)
 * `name` — name value of the eddystone.
 * `power` — power value of the eddystone.

### Function removeEddystone
```Objective-C
- (void)removeEddystone:(int32_t)subLocId
            namespaceId:(nonnull NSString *)namespaceId
             instanceId:(nonnull NSString *)instanceId;
```

Function is used for removing existing eddystone on the location.

##### Parameters
 * `subLocId` — id of the sublocation, where eddystone should be added.
 * `namespaceId` — namespace id value of the eddystone.
 * `instanceId` — instance id value of the eddystone.

### Function addWifi
```Objective-C
- (void)addWifi:(int32_t)subLocId
            mac:(nonnull NSString *)mac
          point:(nonnull NCPoint *)point
           name:(nonnull NSString *)name;
```

Function is used for adding wifi to the location.

##### Parameters
 * `subLocId` — id of the sublocation, where wifi should be added.
 * `mac` — mac address of the wifi. (Without `:`, i.e. 001122334455)
 * `point` — position of the wifi on the map. (In metric coordinates)
 * `name` — name value of the wifi.

### Function editWifi
```Objective-C
- (void)editWifi:(int32_t)subLocId
             mac:(nonnull NSString *)mac
           point:(nonnull NCPoint *)point
            name:(nonnull NSString *)name;
```

Function is used for editing existing wifi on the location. MAC address is used for finding this wifi. User can edit only last two values.

##### Parameters
 * `subLocId` — id of the sublocation, where wifi should be added.
 * `mac` — mac address of the wifi. (Without `:`, i.e. 001122334455)
 * `point` — position of the wifi on the map. (In metric coordinates)
 * `name` — name value of the wifi.

### Function removeWifi
```Objective-C
- (void)removeWifi:(int32_t)subLocId
               mac:(nonnull NSString *)mac;
```

Function is used for removing existing wifi on the location.

##### Parameters
 * `subLocId` — id of the sublocation, where wifi should be added.
 * `mac` — mac address of the wifi. (Without `:`, i.e. 001122334455)

### Function commitChanges
```Objective-C
- (void)commitChanges;
```

Function is used for applying current transmitters changes and uploading them to the server. 
