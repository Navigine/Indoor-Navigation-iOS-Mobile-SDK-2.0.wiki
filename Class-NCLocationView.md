NCLocationView class is used for showing the map and its elements on the device screen.

```Objective-C
@interface NCLocationView : UIView

@property (weak, nonatomic, nullable) id<NCGestureRecognizerDelegate> gestureDelegate;

- (NCCircleMapObject *) createCircleMapObject;

- (void)addCircleMapObject: (NCCircleMapObject *)mapObject;

- (void)setCircleMapObjects: (NSArray<NCCircleMapObject *> *)mapObjects withVisibility: (bool) visibility;

- (nullable NCCircleMapObject *) getObjectAt: (NCPoint *)point;

- (NCLineMapObject *) createLineMapObject;

- (void)addLineMapObject: (NCLineMapObject *)mapObject;

- (void)setLineMapObjects: (NSArray<NCLineMapObject *> *)mapObjects withVisibility: (bool) visibility;

- (NCTextureMapObject *) createTextureMapObject;

- (void) addTextureMapObject: (NCTextureMapObject *)mapObject;

- (void)setTextureMapObjects: (NSArray<NCTextureMapObject *> *)mapObjects withVisibility: (bool) visibility;

- (NCPoint *) screenToMetricCoordinates: (NCPoint *) point;

- (void) setSublocation: (int) sublocationId;

- (void) setTargetPoint: (NCPoint *) point;

- (void) showBeacons: (bool) visibility;

- (void) showEddystones: (bool) visibility;

- (void) showWifis: (bool) visibility;

- (void) showVenues: (bool) visibility;

- (void) setBackgroundColor: (float) red green: (float) green blue: (float) blue alpha: (float) alpha;

- (void) setMaxScale: (float) scale;

- (void) setMinScale: (float) scale;

- (void) setZoomScale: (float) scale;

- (void) attachToPosition: (bool) status;

@end
```

## Public fields

* `gestureDelegate` - gesture delegate is used for realising [[NCGestureRecognizerDelegate delegate|Delegate-NCGestureRecognizerDelegate]] which will be used for working with handled gestures.

## Public methods

### Function setSublocation
```Objective-C
- (void) setSublocation: (int) sublocationId;
```

Function sets the sublocation for current downloaded and set location.

##### Parameters
 * `sublocationId` — id of the sublocation.

### Function showBeacons
```Objective-C
- (void) showBeacons: (bool) visibility;
```

Function is used for showing and hiding all the beacons on the map.

##### Parameters
 * `visibility` — visibility status of beacons.

### Function showEddystones
```Objective-C
- (void) showEddystones: (bool) visibility;
```

Function is used for showing and hiding all the eddystones on the map.

##### Parameters
 * `visibility` — visibility status of eddystones.

### Function showWifis
```Objective-C
- (void) showWifis: (bool) visibility;
```

Function is used for showing and hiding all the wifi elements on the map.

##### Parameters
 * `visibility` — visibility status of wifi elements.

### Function showVenues
```Objective-C
- (void) showVenues: (bool) visibility;
```

Function is used for showing and hiding all the venues on the map.

##### Parameters
 * `visibility` — visibility status of venues.

### Function setTargetPoint
```Objective-C
- (void) setTargetPoint: (NCPoint *) point;
```

Function is used for setting the target point on the map for making the route.

##### Parameters
 * `point` — point on the map in screen coordinates.

### Function getObjectAt
```Objective-C
- (nullable NCCircleMapObject *) getObjectAt: (NCPoint *)point;
```

Function is used for getting circle map object at screen point.

##### Parameters
 * `point` — point on the map in screen coordinates.

##### Return value
[[NCCircleMapObject class|class-NCCircleMapObject]] element.

### Function createCircleMapObject
```Objective-C
- (NCCircleMapObject *) createCircleMapObject;
```

Function is used for creating circle map object and getting it.

##### Return value
[[NCCircleMapObject class|class-NCCircleMapObject]] element, which could be modified by the user.

### Function addCircleMapObject
```Objective-C
- (void)addCircleMapObject: (NCCircleMapObject *)mapObject;
```

Function is used for adding circle map object to the map.

##### Parameters
 * `mapObject` — previously created circle map object.

### Function setCircleMapObjectsVisibility
```Objective-C
- (void)setCircleMapObjects: (NSArray<NCCircleMapObject *> *)mapObjects withVisibility: (bool) visibility;
```

Function is used for changing the visibility of circle map objects.

##### Parameters
 * `mapObjects` — list of circle map objects added to the map.
 * `visibility` — visibility status to be set.

### Function createTextureMapObject
```Objective-C
- (NCTextureMapObject *) createTextureMapObject;
```

Function is used for creating texture map object and getting it.

##### Return value
[[NCTextureMapObject class|class-NCTextureMapObject]] element, which could be modified by the user.

### Function addTextureMapObject
```Objective-C
- (void) addTextureMapObject: (NCTextureMapObject *)mapObject;
```

Function is used for adding texture map object to the map.

##### Parameters
 * `mapObject` — previously created texture map object.

### Function setTextureMapObjectsVisibility
```Objective-C
- (void)setTextureMapObjects: (NSArray<NCTextureMapObject *> *)mapObjects withVisibility: (bool) visibility;
```

Function is used for changing the visibility of texture map objects.

##### Parameters
 * `mapObjects` — list of texture map objects added to the map.
 * `visibility` — visibility status to be set.

### Function createLineMapObject
```Objective-C
- (NCLineMapObject *) createLineMapObject;
```

Function is used for creating line map object and getting it.

##### Return value
[[NCLineMapObject class|class-NCLineMapObject]] element, which could be modified by the user.

### Function addLineMapObject
```Objective-C
- (void)addLineMapObject: (NCLineMapObject *)mapObject;
```

Function is used for adding line map object to the map.

##### Parameters
 * `mapObject` — previously created line map object.

### Function setLineMapObjectsVisibility
```Objective-C
- (void)setLineMapObjects: (NSArray<NCLineMapObject *> *)mapObjects withVisibility: (bool) visibility;
```

Function is used for changing the visibility of line map objects.

##### Parameters
 * `mapObjects` — list of line map objects added to the map.
 * `visibility` — visibility status to be set.

### Function screenToMetricCoordinates
```Objective-C
- (NCPoint *) screenToMetricCoordinates: (NCPoint *) point;
```

Function is used for converting screen coordinates to the metric coordinates.

##### Parameters
 * `point` — point on the map in screen coordinates.

### Function setBackgroundColor
```Objective-C
- (void) setBackgroundColor: (float) read green: (float) green blue: (float) blue alpha: (float) alpha;
```

Function is used for setting the background color of screen.

##### Parameters
 * `red` — red color in range 0..1.
 * `green` — green color in range 0..1.
 * `blue` — blue color in range 0..1.
 * `alpha` — alpha color in range 0..1.

### Function setMaxScale
```Objective-C
- (void) setMaxScale: (float) scale;
```

Function is used for setting the maximum scale value.

##### Parameters
 * `scale` — maximum scale value. Default value is 100.

### Function setMinScale
```Objective-C
- (void) setMinScale: (float) scale;
```

Function is used for setting the minimum scale value.

##### Parameters
 * `scale` — minimum scale value. Default value is 1.

### Function setZoomScale
```Objective-C
- (void) setZoomScale: (float) scale;
```

Function is used for setting current scale value.

##### Parameters
 * `scale` — current scale value. Number should be in the range of minimum and maximum scale values.

### Function attachToPosition
```Objective-C
- (void) attachToPosition: (bool) status;
```

Function is used for attaching the screen movements to the user position.

##### Parameters
 * `status` — if value set to true, screen will be attached to the user position and will move regarding it.