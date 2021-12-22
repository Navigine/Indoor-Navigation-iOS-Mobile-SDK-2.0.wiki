NCPickListener delegate is used for delivering picked map objects

```Objective-C
@protocol NCPickListener <NSObject>

- (void)onMapObjectPickComplete:(nullable NCMapObjectPickResult *)mapObjectPickResult
                 screenPosition:(nonnull NCPoint *)screenPosition;

@end
```
