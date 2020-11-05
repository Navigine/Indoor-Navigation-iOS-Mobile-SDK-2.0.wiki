NCLocationEditListener provides a callback to be invoked when the location will be changed or uploaded using [[NCLocationEditManager class|Class-NCLocationEditManager]]. The callback is invoked in the UI thread.

Referenced from: [[NCLocationEditManager|Class-NCLocationEditManager]].

```Objective-C
@protocol NCLocationEditListener

- (void)onLocationUploaded;

- (void)onUploadProgress:(int32_t)received
                   total:(int32_t)total;

- (void)onLocationEditError:(nullable NSError *)error;

@end
```