# Introduction

This page contains the formal description of Navigine-SDK 2.0 API: a list of classes
and their public fields and methods which provide the following functionality:
 * automatically downloading location maps from the server;
 * indoor device navigation;
 * building routes between the two or more points within the location;
 * showing advertising notifications.

# Navigine SDK classes with some description

The following API can be used for building your own iOS apps using our
Navigation library.

## Navigine Sdk

**[[Class NCNavigineSdk|Class-NCNavigineSdk]]** is the main class of Navigation
library. It contains a list of static functions for initializing library, and 
list of functions for getting access to the managers, each of which will provide
different opportunities for working with SDK.

## Managers

**[[Class NCLocationListManager|Class-NCLocationListManager]]** is used for working with the list of locations. 
It provides public function for adding and removing [[NCLocationListListener|Class-NCLocationListListener]] callback.

**[[Class NCLocationManager|Class-NCLocationManager]]** is used for working with NCLocation. It
loads location, keeps it up to date with the server version, and provides public functions 
for adding [[NCLocationListener|Class-NCLocationListener]] callback and for setting current location.

**[[Class NCNavigationManager|Class-NCNavigationManager]]** is used for working with position. It provides public functions for starting and stopping log recording, and for adding [[NCPositionListener|Class-NCPositionListener]] callback which will notify about new position.

**[[Class NCRouteManager|Class-NCRouteManager]]** is used for working with routes and user position. It depends from NavigationManager and provides public functions for making route, setting target position, adding [[NCRouteListener|Class-NCRouteListener]] callback which will provide updated paths up to your target point, etc.

**[[Class NCZoneManager|Class-NCZoneManager]]** is used for working with the zones. It provides public function for adding [[NCZoneListener|Class-NCZoneListener]] callback which will notify about entering or leaving zones.

**[[Class NCNotificationManager|Class-NCNotificationManager]]** is used for working with the notifications. It provides public function for adding 
[[NCNotificationListener|Class-NCNotificationListener]] callback which will notify after seeing the beacon with some notification.

**[[Class NCMeasurementManager|Class-NCMeasurementManager]]** is used for working with the sensors and signals. It contains public functions for adding [[NCMeasurementListener|Class-NCMeasurementListener]] which will provide  the current signals and sensors data.

**[[Class NCLocationEditManager|Class-NCLocationEditManager]]** is used for editing [[NCLocation|Class-NCLocation]] elements and uploading changes to the server. It provides public functions for editing most of the transmitters, uploading changes, and adding [[NCLocationEditListener|Class-NCLocationEditListener]] callback which will notify about location changes and uploading statuses.

**[[Class NCResourceManager|Class-NCResourceManager]]** provides public functions for working with the images, user events and files, working with recorded logs.

## Location elements

**[[Class NCLocation|Class-NCLocation]]** contains location parameters: identifier,
name, version, a list of sublocations, etc.

**[[Class NCSublocation|Class-NCSublocation]]** contains sublocation parameters:
identifier, name, width, height, list of transmitters of all types, etc.

**[[Class NCCategory|Class-NCCategory]]** contains category parameters: identifier,
name and image id.

**[[Class NCVenue|Class-NCVenue]]** contains venue parameters: identifier, 
name, major, phone, description, point, etc.

**[[Class NCZone|Class-NCZone]]** contains zone parameters: identifier, 
name, uuid, guid, alias, point, etc.

#### Transmitters

  * **[[Class NCBeacon|Class-NCBeacon]]** contains beacon parameters: name, major, minor, uuid, power, point, etc.

  * **[[Class NCEddystone|Class-NCEddystone]]** contains eddystone parameters: name, namespace id, instance id, power, point, etc.

  * **[[Class NCWifi|Class-NCWifi]]** contains wifi parameters: name, uuid, point, etc.

## Location View classes

**[[Class NCLocationView|Class-NCLocationView]]** is used for displaying the location and elements on it, for making routes, adding map elements and working with gestures.

**[[Class NCCircleMapObject|Class-NCCircleMapObject]]** is used for displaying the circle objects on map with different styles.

**[[Class NCPolyLineMapObject|Class-NCPolyLineMapObject]]** is used for displaying the poly-line objects on map with different styles.

**[[Class NCIconMapObject|Class-NCIconMapObject]]** is used for displaying the image objects on map with different styles.

## Listeners

**[[NCLocationListListener|Class-NCLocationListListener]]** is used for notifying user about new [[NCLocationInfo|Class-NCLocationInfo]] list loaded from server.

**[[NCLocationListener|Class-NCLocationListener]]** is used for notifying user after successfully setting the [[NCLocation|Class-NCLocation]].

**[[NCPositionListener|Class-NCPositionListener]]** is used for notifying user after the [[NCPosition|Class-NCPosition]] will be changed.

**[[NCRouteListener|Class-NCRouteListener]]** is used for notifying user after the new [[NCRoutePaths|Class-NCRoutePath]] will be calculated for the current target point.

**[[NCZoneListener|Class-NCZoneListener]]** is used for notifying user after the [[NCZone|Class-NCZone]] will be entered or leaved.

**[[NCNotificationListener|Class-NCNotificationListener]]** is used for notifying user after the [[NCNotification|Class-NCNotification]] will be handled from some beacon.

**[[NCLocationEditListener|Class-NCLocationEditListener]]** is used for notifying user after the [[NCLocation|Class-NCLocation]] will be changed or its changes will be uploaded.

**[[NCMeasurementListener|Class-NCMeasurementListener]]** is used for notifying user after the new scanned sensors and signals will be arrived.

**[[NCResourceListener|Class-NCResourceListener]]** is used for notifying when the image is loaded or failed.

**[[NCResourceUploadListener|Class-NCResourceUploadListener]]** is used for notifying when the file is loaded to the server or failed. 

## Secondary classes

**[[Class NCNotification|Class-NCNotification]]** contains notification parameters: identifier, 
title, content and image id.

**[[Class NCPosition|Class-NCPosition]]** contains position parameters: identifier, 
point, time, list of [[NCRoutePaths|Class-NCRoutePath]], etc.

**[[Class NCSignalMeasurement|Class-NCSignalMeasurement]]** contains signal parameters: identifier, 
type, rssi and distance.

**[[Class NCSensorMeasurement|Class-NCSensorMeasurement]]** contains sensor parameters: type and its values.

**[[Class NCImage|Class-NCImage]]** contains image parameters and could be used for getting Bitmap: data, width, height.

**[[Class NCRoutePath|Class-NCRoutePath]]** contains route path parameters: length, 
list of [[NCRouteEvents|Class-NCRouteEvent]], list of [[NCLocationPoints|Class-NCLocationPoint]].

**[[Class NCRouteEvent|Class-NCRouteEvent]]** contains route event parameters: distance, 
value, route event type.

**[[Class NCLocationPoint|Class-NCLocationPoint]]** contains location point parameters: location id, sublocation id, point.

**[[Class NCLocationInfo|Class-NCLocationInfo]]** contains location info parameters: identifier, name, version.

**[[Class NCBitmapRegionDecoder|Class-NCBitmapRegionDecoder]]** is used for getting `UIImage` from bytes array.

# System requirements

Navigation library works on the following iOS devices:
* iOS >= 10.0;
* Support for Bluetooth 4.0 on the device;
* CPU architecture is on of the following: arm, arm64, x86, x86_64.

# Useful links and tutorials

**[[Getting Started|Getting-Started]]** page provides a short guide for starting using Navigation library
in your own applications.

[NCLocationManager tutorial](https://github.com/Navigine/Indoor-Navigation-iOS-Mobile-SDK-2.0/wiki/Location-Manager-tutorial) page explains in detail how to work with location.

[NCAsyncRouteManager tutorial](https://github.com/Navigine/Indoor-Navigation-iOS-Mobile-SDK-2.0/wiki/NCAsyncRouteManager-tutorial) page is used for evaluating route path from point to point.

[NCNavigationManager tutorial](https://github.com/Navigine/Indoor-Navigation-iOS-Mobile-SDK-2.0/wiki/NCNavigationManager-tutorial) page for evaluating navigation and calculating users' position.