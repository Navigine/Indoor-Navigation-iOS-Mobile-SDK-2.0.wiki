NCCategory class is used for storing venue categories.

Referenced from: [[NCLocation|Class-NCLocation]], [[NCVenue|Class-NCVenue]].

```Objective-C
@interface NCCategory : NSObject
- (nonnull instancetype)initWithId:(int32_t)id
                              name:(nonnull NSString *)name
                           imageId:(nullable NSString *)imageId;
+ (nonnull instancetype)categoryWithId:(int32_t)id
                                  name:(nonnull NSString *)name
                               imageId:(nullable NSString *)imageId;

@property (nonatomic, readonly) int32_t id;

@property (nonatomic, readonly, nonnull) NSString * name;

@property (nonatomic, readonly, nullable) NSString * imageId;

@end
```

## Public fields

* `id` - category identifier
* `name` - location's name in personal account
* `imageId` - image id, which could be used for getting [[NCImage|Class-NCImage]] using [[NCResourceManager|Class-NCResourceManager]]