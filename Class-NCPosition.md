NCPosition class is used for storing the route path between the two points on the location.

Referenced from: [[NCPositionListener|Class-NCPositionListener]].

```Objective-C
@interface NCPosition : NSObject

@property (nonatomic, readonly, nonnull) NCPoint * point;

@property (nonatomic, readonly) int32_t locationId;

@property (nonatomic, readonly) int32_t sublocationId;

@property (nonatomic, readonly) float accuracy;

@property (nonatomic, readonly) float azimuth;

@end
```

## Public fields

* `locationId` - location id of the position
* `sublocationId` - sublocation id of the position
* `accuracy` -  position's accuracy
* `azimuth` - position's azimuth
* `point` - position's X and Y coordinates in meters as Point (within the sublocation)
