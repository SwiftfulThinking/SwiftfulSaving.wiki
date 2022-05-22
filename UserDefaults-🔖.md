First, create a `UDService`.

```swift
let service = UDService(suiteName: "random")
```

In order to save an object to UserDefaults, it must conform to `UDSerializable`. 

For convenience, the following have default conformances:
- Bool
- Int
- UInt
- Float
- Double
- String
- URL
- Date
- Data
- Array
- Set
- Dictionary
- Raw Representable types

Perform CRUD operations with 1 line of code:

```swift
let object = try await service.object(key: String) // read
```
```swift
try await service.save(object: object, key: key) // write
```
```swift
try await service.delete(key: key) // delete
```
