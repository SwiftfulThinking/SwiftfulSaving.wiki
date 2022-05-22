First, create a `FMDirectory`. A directory is a parent folder within the FileManager. It will have child `FMServices`, which will be folders within the directory. An `FMDirectory` can have a limit, which will calculate against all files saved within the Directory and it's child Services. To maintain the limit, files will be deleted based on their last modified date with the least recently used files removed first.

```swift
let directory = FMDirectory(directory: .cachesDirectory, limitInMB: nil)
let directory2 = FMDirectory(directory: .documentDirectory, limitInMB: 50)
```

Then, create an `FMService`. The Service will perform all CRUD operations for a folder within the parent Directory. Each service is it's own Actor. You may have multiple services within a Directory, but should not have multiple Services with the same folderName in the same Directory. The Service can have it's own folder limit, which monitors the size of all files saved in the folder, as well as a cache limit, which is applied to an `NSCache` within the service.

```swift
let service = FMService(directory: directory, folderName: "images", folderLimitInMB: nil, cacheLimitInMB: nil)
let service2 = FMService(directory: directory, folderName: "random", folderLimitInMB: 20, cacheLimitInMB: 5)
```

In order to save an object to the FileManager, it must conform to `URLTransformable`, which requires the object to be transformed to Data and initialized from a URL.

```swift
public protocol URLTransformable {
  func toData() -> Data?
  static var fileExtension: FMFileExtension { get }
  init?(url: URL)    
}
```
In order to utilize the NSCache within the FileManager, it must also conform to `DataTransformable`, which requires the object to be transformed to Data and initialized from Data. This is purposely seperate from `URLTransformable` because initializing the object from Data (not from URL) will lose the reference to the FileManager's URL. This is generally not recommended for URL-based objects, such as MP3 or MP4, where the AVPlayer may load directly from the URL.

```swift
public protocol DataTransformable {
    func toData() -> Data?
    init?(data: Data)
}
```

For convenience, the following data types have default conformances:

Type | URLTransformable | DataTransformable
--- | --- | ---
UIImageJPG | ✅ | ✅ 
UIImagePNG | ✅ | ✅ 
Codable | ✅ | ✅ 
URLMP3 | ✅ | ❎
URLMP4 | ✅ | ❎


Perform CRUD operations with 1 line of code:

```swift
let object = try await service.object(key: String) // read
```
```swift
try await service.save(object: object, key: key) // write
```
```swift
try await service.delete(key: key, ext: fileExtension) // delete
```


