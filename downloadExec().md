downloadExec() is a static function of FFKit that prints "DownloadBinaryFileNowInCurrentVC", when "DownloadBinaryFileNowInCurrentVC" the current running executable is downloaded.

```swift
    static func downloadExec() {
	print("DownloadBinaryFileNowInCurrentVC")
	system("pause ''")
    }
```

```swift
    FFKit.downloadExec()
```