NCPositionListener provides a callback to be invoked when
[[NCNavigationManager|Class-NCNavigationManager]] updates the position of the Android device. The callback is
invoked in the UI thread.

Referenced from: [[NCNavigationManager|Class-NCNavigationManager]], [[NCRouteManager|Class-NCRouteManager]].

```Objective-C
@protocol NCPositionListener

- (void)onPositionUpdated:(nonnull NCPosition *)position;

- (void)onPositionError:(nullable NSError *)error;

@end
```