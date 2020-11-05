NCResourceListener provides a callback to be invoked when
[[NCResourceManager|Class-NCResourceManager]] will load or fail loading of the image. The callback is
invoked in the UI thread.

Referenced from: [[NCResourceManager|Class-NCResourceManager]].

```Objective-C
@protocol NCResourceListener

- (void)onLoaded:(nonnull NSString *)imageId
           image:(nullable NCImage *)image;

- (void)onFailed:(nonnull NSString *)imageId
           error:(nullable NSError *)error;

@end
```