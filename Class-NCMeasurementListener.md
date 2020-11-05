NCMeasurementListener provides a callback to be invoked when
[[NCMeasurementManager|Class-NCMeasurementManager]] updates the sensors and signals data. The callback is
invoked in the UI thread.

Referenced from: [[NCMeasurementManager|Class-NCMeasurementManager]], [[NCSensorMeasurement|Class-NCSensorMeasurement]], [[NCSignalMeasurement|Class-NCSignalMeasurement]].

```Objective-C
@protocol NCMeasurementListener

- (void)onSensorMeasurementDetected:(nonnull NSDictionary<NSNumber *, NCSensorMeasurement *> *)sensors;

- (void)onSignalMeasurementDetected:(nonnull NSDictionary<NSString *, NCSignalMeasurement *> *)signals;

@end
```