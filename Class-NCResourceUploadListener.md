NCResourceUploadListener provides a callback to be invoked when
[[NCResourceManager|Class-NCResourceManager]] will load or fail loading of the user file to the server. The callback is
invoked in the UI thread.

Referenced from: [[NCResourceManager|Class-NCResourceManager]].

```Objective-C
@protocol NCResourceUploadListener

- (void)onUploaded;

- (void)onFailed:(nullable NSError *)error;

@end
```