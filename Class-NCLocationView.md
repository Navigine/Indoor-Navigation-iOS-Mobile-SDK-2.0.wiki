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


### Function getZoomFactor / setZoomFactor
ZoomFactor — pixels per meter parameter how to scale location view

```Objective-C
- (float) getZoomFactor;
```

Function is used for getting current zoom factor of location view

##### Return value
`float` - current zoom factor

```Objective-C
- (void) setZoomFactor: (float) zoomFactor;
```

Set zoom factor of the location view

##### Parameters
 * `zoomFactor` — pixels per meter value
====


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