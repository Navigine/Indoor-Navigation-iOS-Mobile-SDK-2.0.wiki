To start using Navigation library in your project you should do the following steps.

##### Step 1
Register on http://client.navigine.com, create a location and get your personal security key in the profile (it has the form 16 hexadecimal digits: `XXXX-XXXX-XXXX-XXXX`).

##### Step 2
Download "[[Navigine framework|https://github.com/Navigine/iOS-SDK-2.0/blob/main/Frameworks/navigine.framework.zip]]", unzip it and add it to the your project. 

##### Step 3
Set your user hash and server and get instance of Navigine SDK:

```Swift
// Set user hash and server before getting the instance of [[NavigineSdk|class-NavigineSdk]]

var mNavigineSdk: NCNavigineSdk?

NCNavigineSdk.setUserHash(mUserHash) // your user hash from the server
NCNavigineSdk.setServer(mLocationServer) // your server url (by default `https://api.navigine.com`)
mNavigineSdk = NCNavigineSdk.getInstance()
```

##### Step 4

Get instance of [[NCLocationManager|class-NCLocationManager]], set [[NCLocationListener|class-NCLocationListener]]and download a location archive from the server using the following (or similar) code:

```Swift
var mLocationManager = mNavigineSdk?.getLocationManager()
mLocationManager.add(self)
mLocationManager.setLocation(/* your location id */)

...

extension YourControllerClass: NCLocationListener {
    func onLocationLoaded(_ location: NCLocation?) {
        // do smth with location
    }
    
    func onDownloadProgress(_ received: Int32, total: Int32) {
        // do smth with download progress
    }
    
    func onLocationFailed(_ error: Error?) {
        // do smth with error
    }
}

```

##### Step 5
If location archive was successfully loaded you can start navigation (see [[NCNavigationManager|Class-NCNavigationManager]] for details). You can set the [[NCLocationView|Class-NCLocationView]] and it will display your position, or you can use [[NCNavigationManager|Class-NCNavigationManager]] and get updates about your position through [[NCPositionListener|Class-NCPositionListener]].

```Swift
var mNavigationManager = mNavigineSdk?.getNavigationManager()
mNavigationManager.add(self)

...

extension YourControllerClass: NCPositionListener {
    func onPositionUpdated(_ position: NCPosition) {
        // do smth with position
    }

    func onPositionError(_ error: Error?) {
        // do smth with error
    }
}
```
