NCLocation class is used for storing location parameters: identifier, version,
name, a list of sublocations, etc. NCLocation instance can be obtained from [[NCLocationManager|class-NCLocationManager]]
using [[NCLocationListeners'|class-NCLocationListener]] callback, when the location is loaded.

Referenced from: [[NCLocationManager|Class-NCLocationManager]].

## Public fields

* `id` - location's id in personal account
* `version` - location's version
* `name` - location's name in personal account
* `descript` - location's description in personal account
* `sublocations` - array with sublocations of your location
* `categories` - array with categories of your location

## Public methods

### Function getSublocationById
```Objective-C
- (nullable NCSublocation *)getSublocationById:(int32_t)id;
```
Function is used for obtaining a sublocation with the specified identifier from the current location.

##### Parameters
 * `id` — the sublocation identifier.

##### Return value
The [[NCSublocation|Class-NCSublocation]] of the current location with the specified
identifier, if it exists. If sublocation with the specified identifier doesn't
exist, function returns `null`.

### Function getCategoryById
```Objective-C
- (nullable NCCategory *)getCategoryById:(int32_t)id;
```
Function is used for obtaining a category with the specified identifier from the current location.

##### Parameters
 * `id` — the category identifier.

##### Return value
The [[NCCategory |Class-NCCategory]] of the current location with the specified
identifier, if it exists. If category with the specified identifier doesn't
exist, function returns `null`.
