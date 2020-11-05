NCMeasurementManager class is used for notifying about scanned signals and sensors.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addMeasurementListener
```Objective-C
- (void)addMeasurementListener:(nullable id<NCMeasurementListener>)listener;
```

Function is used for adding [[NCMeasurementListener|Class-NCMeasurementListener]] class element which will notify about scanned signals and sensors.

##### Parameters
 * `listener` — [[NCMeasurementListener|Class-NCMeasurementListener]] class element.

### Function removeMeasurementListener
```Objective-C
- (void)removeMeasurementListener:(nullable id<NCMeasurementListener>)listener;
```

Function is used for removing previously added [[NCMeasurementListener|Class-NCMeasurementListener]] class element.

##### Parameters
 * `listener` — [[NCMeasurementListener|Class-NCMeasurementListener]] class element.
