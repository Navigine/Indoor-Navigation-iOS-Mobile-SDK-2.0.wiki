NCNavigationManager class is used for evaluating navigation and calculating users' position.

Look our [tutorial](https://github.com/Navigine/Indoor-Navigation-iOS-Mobile-SDK-2.0/wiki/NCNavigationManager-tutorial) about NCNavigationManager  usage 

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addPositionListener
```Objective-C
- (void)addPositionListener:(nullable id<NCPositionListener>)listener;
```

Function is used for adding [[NCPositionListener|Class-NCPositionListener]] class element which will notify about new user position.

##### Parameters
 * `listener` — [[NCPositionListener|Class-NCPositionListener]] class element.

### Function startLogRecording
```Objective-C
- (void)startLogRecording;
```

Function is used for starting log recording.

### Function stopLogRecording
```Objective-C
- (void)stopLogRecording;
```

Function is used for stopping log recording, which will be saved as `.log` file.
