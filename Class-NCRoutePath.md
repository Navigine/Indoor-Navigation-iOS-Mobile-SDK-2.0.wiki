NCRoutePath class is used for storing the route path between the two points on the location.

Referenced from: [[NCPosition|Class-NCPosition]], [[NCRouteListener|Class-NCRouteListener]].

```Objective-C
@interface NCRoutePath : NSObject

@property (nonatomic, readonly) float length;

@property (nonatomic, nonnull, readonly) NSArray<NCRouteEvent *> * events;

@property (nonatomic, nonnull, readonly) NSArray<NCLocationPoint *> * points;

@end
```

## Public fields

* `length` - route length (in meters)
* `events` - sequence of route events on the route path (see class [[NCRouteEvent|class-NCRouteEvent]])
* `points` - sequence of points composing the path (see class [[NCLocationPoint|class-NCLocationPoint]])
