NCLocationView class is used for showing the map and its elements on the device screen.

```Objective-C
@interface NCLocationView : UIView

- (instancetype)initWithFrame:(CGRect)frame;

- (void) setSublocationId: (int) sublocationId;

- (NCCircleMapObject *) addCircleMapObject;

- (bool) removeCircleMapObject: (NCCircleMapObject *) circleMapObject;

- (NCIconMapObject *) addIconMapObject;

- (bool) removeIconMapObject: (NCIconMapObject *) iconMapObject;

- (NCPolylineMapObject *) addPolylineMapObject;

- (bool) removePolylineMapObject: (NCPolylineMapObject *) polylineMapObject;

- (void) requestRender;

- (void)pickMapObjectAt:(CGPoint)viewPosition;

@property (assign, nonatomic) CGFloat minZoomFactor;

@property (assign, nonatomic) CGFloat maxZoomFactor;

@property (assign, nonatomic) CGFloat zoomFactor;

@end
```

## Public fields

* `gestureDelegate` - gesture delegate is used for realising [[NCGestureRecognizerDelegate delegate|Delegate-NCGestureRecognizerDelegate]] which will be used for working with handled gestures.

## Public methods

### Function setSublocation
```Objective-C
- (void) setSublocationId: (int) sublocationId;
```

Function sets the sublocation for current downloaded and set location.

##### Parameters
 * `sublocationId` — id of the sublocation.


### Functions addCircleMapObject / removeCircleMapObject
```Objective-C
- (NCCircleMapObject *) addCircleMapObject;
```

Function is used for creating circle map object on location view and getting it.

##### Return value
[[NCCircleMapObject class|class-NCCircleMapObject]] element.


```Objective-C
- (bool) removeCircleMapObject: (NCCircleMapObject *) circleMapObject;
```

Function is used for removing circle map object from location view

##### Parameters
 * `circleMapObject` — [[NCCircleMapObject class|class-NCCircleMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong

### Functions addIconMapObject / removeIconMapObject
```Objective-C
- (NCIconMapObject *) addIconMapObject;
```

Function is used for creating icon map object on location view and getting it.

##### Return value
[[NCIconMapObject class|class-NCIconMapObject]] element.


```Objective-C
- (bool) removeIconMapObject: (NCIconMapObject *) iconMapObject;
```

Function is used for removing icon map object from location view

##### Parameters
 * `iconMapObject` — [[NCIconMapObject class|class-NCIconMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong

### Functions addPolylineMapObject / removePolylineMapObject
```Objective-C
- (NCPolylineMapObject *) addPolylineMapObject;
```

Function is used for creating polyline map object on location view and getting it.

##### Return value
[[NCPolylineMapObject class|class-NCPolylineMapObject]] element.


```Objective-C
- (bool) removePolylineMapObject: (NCPolylineMapObject *) polylineMapObject;
```

Function is used for removing polyline map object from location view

##### Parameters
 * `polylineMapObject` — [[NCPolylineMapObject class|class-NCPolylineMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong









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