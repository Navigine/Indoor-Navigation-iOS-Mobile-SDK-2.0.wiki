NCLocationListManager class is used for downloading locations list from the server and providing it to the user.

Referenced from: [[NCNavigineSdk|Class-NCNavigineSdk]].

## Public methods

### Function addLocationListListener
```Objective-C
- (void)addLocationListListener:(nullable id<NCLocationListListener>)listener;
```

Function is used for adding [[NCLocationListListener|Class-NCLocationListListener]] class element which will notify about newly downloaded location info list.

##### Parameters
 * `listener` — [[NCLocationListListener|Class-NCLocationListListener]] class element.


### Function removeLocationListListener
```Objective-C
- (void)removeLocationListListener:(nullable id<NCLocationListListener>)listener;
```

Function is used for removing previously added [[NCLocationListListener|Class-NCLocationListListener]] class element.

##### Parameters
 * `listener` — [[NCLocationListListener|Class-NCLocationListListener]] class element.
