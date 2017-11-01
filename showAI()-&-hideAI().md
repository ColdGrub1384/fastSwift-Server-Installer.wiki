showAI() and hideAI() are static functions from FFKit that prints "Show activity" or "Hide activity".
When "Show activity" is printed, fastSwift show an activity indicator, and hide it when "Hide activity" is printed.

```swift
    static func showAI() {
	print("Show activity")
    }

    static func hideAI() {
	print("Hide activity")
    }
```

```swift
FFKit.showAI()
FFKit.hideAI()
```