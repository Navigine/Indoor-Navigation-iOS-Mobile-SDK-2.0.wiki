NCZoneListener provides a callback to be invoked when [[NCZoneManager|Class-NCZoneManager]] detects entering/leaving zone events. The callback is invoked in the UI thread.

Referenced from: [[NCZoneManager|Class-NCZoneManager]], [[NCZone|Class-NCZone]].

```Objective-C
@protocol NCZoneListener

- (void)onEnterZone:(nullable NCZone *)zone;

- (void)onLeaveZone:(nullable NCZone *)zone;

@end

```
