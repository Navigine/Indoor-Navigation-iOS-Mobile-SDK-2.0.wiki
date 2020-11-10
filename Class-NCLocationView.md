NCLocationView class is used for showing the map and its elements on the device screen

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
```java
- (NCCircleMapObject *) createCircleMapObject;
```

Function is used for creating circle map object and getting it.

##### Return value
[[CircleMapObject class|class-CircleMapObject]] element, which could be modified by the user.

### Function addCircleMapObject
```java
public void addCircleMapObject(CircleMapObject mapObject)
```

Function is used for adding circle map object to the map.

##### Parameters
 * `mapObject` — previously created circle map object.

### Function setCircleMapObjectsVisibility
```java
public void setCircleMapObjectsVisibility(List<CircleMapObject> mapObjects, boolean visibility)
```

Function is used for changing the visibility of circle map objects.

##### Parameters
 * `mapObjects` — list of circle map objects added to the map.
 * `visibility` — visibility status to be set.

### Function createTextureMapObject
```java
public TextureMapObject createTextureMapObject()
```

Function is used for creating texture map object and getting it.

##### Return value
[[TextureMapObject class|class-TextureMapObject]] element, which could be modified by the user.

### Function addTextureMapObject
```java
public void addTextureMapObject(TextureMapObject mapObject)
```

Function is used for adding texture map object to the map.

##### Parameters
 * `mapObject` — previously created texture map object.

### Function setTextureMapObjectsVisibility
```java
public void setTextureMapObjectsVisibility(List<TextureMapObject> mapObjects, boolean visibility)
```

Function is used for changing the visibility of texture map objects.

##### Parameters
 * `mapObjects` — list of texture map objects added to the map.
 * `visibility` — visibility status to be set.

### Function createLineMapObject
```java
public LineMapObject createLineMapObject()
```

Function is used for creating line map object and getting it.

##### Return value
[[LineMapObject class|class-LineMapObject]] element, which could be modified by the user.

### Function addLineMapObject
```java
public void addLineMapObject(LineMapObject mapObject)
```

Function is used for adding line map object to the map.

##### Parameters
 * `mapObject` — previously created line map object.

### Function setLineMapObjectsVisibility
```java
public void setLineMapObjectsVisibility(List<LineMapObject> mapObjects, boolean visibility)
```

Function is used for changing the visibility of line map objects.

##### Parameters
 * `mapObjects` — list of line map objects added to the map.
 * `visibility` — visibility status to be set.

### Function screenToMetricCoordinates
```java
public Point screenToMetricCoordinates(Point screenPoint)
```

Function is used for converting screen coordinates to the metric coordinates.

##### Parameters
 * `screenPoint` — point on the map in screen coordinates.

### Function setBackgroundColor
```java
public void setBackgroundColor(float red, float green, float blue, float alpha)
```

Function is used for setting the background color of screen.

##### Parameters
 * `red` — red color in range 0..1.
 * `green` — green color in range 0..1.
 * `blue` — blue color in range 0..1.
 * `alpha` — alpha color in range 0..1.

### Function setMaxScale
```java
public void setMaxScale(float value)
```

Function is used for setting the maximum scale value.

##### Parameters
 * `value` — maximum scale value. Default value is 100.

### Function setMinScale
```java
public void setMinScale(float value)
```

Function is used for setting the minimum scale value.

##### Parameters
 * `value` — minimum scale value. Default value is 1.

### Function setZoomScale
```java
public void setZoomScale(float value)
```

Function is used for setting current scale value.

##### Parameters
 * `value` — current scale value. Number should be in the range of minimum and maximum scale values.

### Function attachToPosition
```java
public void attachToPosition(boolean value)
```

Function is used for attaching the screen movements to the user position.

##### Parameters
 * `value` — if value set to true, screen will be attached to the user position and will move regarding it.