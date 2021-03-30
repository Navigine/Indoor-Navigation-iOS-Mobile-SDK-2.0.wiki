NCLocationListener provides a callback to be invoked when [[NCLocationManager class|Class-NCLocationManager]] downloads the location from server or load it from the storage. The callback is invoked in the UI thread.

Referenced from: [[NCLocationManager|Class-NCLocationManager]].

```Objective-C
@protocol NCLocationListener

- (void)onLocationLoaded:(nullable NCLocation *)location;

- (void)onDownloadProgress:(int32_t)received
                     total:(int32_t)total;

- (void)onLocationFailed:(nullable NSError *)error;

@end
```