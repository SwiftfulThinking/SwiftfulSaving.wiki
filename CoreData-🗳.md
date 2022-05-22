First, create a `CDContainer`. A container is a parent container within CoreData. It will have child `CDServices`, which will be contexts within the container. The `CDContainer` name should match a .xcdatamodeld file's name.

```swift
let container = CDContainer(name: "CDItemContainer")
```

Then, create an `CDService`. The Service will perform all CRUD operations for a context within the parent container. Each service is it's own Actor. You may have multiple services within a Directory, but should not have multiple Services with the same folderName in the same Directory. The Service can have it's own folder limit, which monitors the size of all files saved in the folder, as well as a cache limit, which is applied to an `NSCache` within the service.

```swift
let service = CDService(container: container, contextName: "contextName")
```

In order to save an object to CoreData, it must conform to `CoreDataTransformable`, which requires the object interact with a CoreData Entity, where the Entity conforms to 'CoreDataIdentifiable'.

```swift
public protocol CoreDataIdentifiable: NSManagedObject {
     var key: String? { get set }
}

public protocol CoreDataTransformable {
    associatedtype Entity: CoreDataIdentifiable
    init?(from: Entity)
    func updatingValues(forEntity: inout Entity)
}
```


Perform CRUD operations with 1 line of code:

```swift
let object = try await service.object(key: String) // read
```
```swift
try await service.save(object: object, key: key) // write
```
```swift
try await service.delete(key: key, type: ObjectType.Self) // delete
```

