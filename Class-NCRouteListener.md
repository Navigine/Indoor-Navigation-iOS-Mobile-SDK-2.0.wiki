NCRouteListener provides a callback to be invoked when [[NCRouteManager |Class-NCRouteManager]] updates the routes to the target point or from point to point. The callback is invoked in the UI thread.

Referenced from: [[NCRouteManager|Class-NCRouteManager]].

```Objective-C
@protocol NCRouteListener

- (void)onPathsUpdated:(nonnull NSArray<NCRoutePath *> *)paths;

@end
```