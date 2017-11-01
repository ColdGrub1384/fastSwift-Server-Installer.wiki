uuid is a static variable in FFKit class that returns the current directory name.
The executable is ran from a directory created by fastSwift from the device's UUID.

```swift
    static var uuid: String {
        return URL(fileURLWithPath:FileManager.default.currentDirectoryPath).lastPathComponent
    }
```

```swift
    let _ = FFKit.uuid
```