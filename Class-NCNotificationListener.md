NCNotificationListener provides a callback to be invoked when [[NCNotificationManager|Class-NCNotificationManager]] detects beacon with notification. The callback is invoked in the UI thread.

Referenced from: [[NCNotificationManager|Class-NCNotificationManager]].

```Objective-C
@protocol NCNotificationListener

- (void)onNotificationLoaded:(nullable NCNotification *)notification;

- (void)onNotificationFailed:(nullable NSError *)error;

@end

```
