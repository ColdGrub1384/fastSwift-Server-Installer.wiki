text(_ text_:String, withAttributes attributes:[FFTextAttributes]) is a static function of FFKit that returns HTML code from text and [FFTextAttributes](https://github.com/ColdGrub1384/fastSwift-Server-Installer/wiki/text%28_-text_%3AString%2C-withAttributes-attributes%3A%5BFFTextAttributes%5D%29/_edit).

```swift
    static func text(_ text_:String, withAttributes attributes:[FFTextAttributes]) -> String {
        var attributes_ = [String]()
	
	for attribute in attributes {
		attributes_.append(attribute.rawValue)
	}
		
	return "<span class='\(attributes_.joined(separator: " "))'>\(text_)</span>"
    } 
```
```swift
let _ = FFKit.text(_ text_:String(), withAttributes attributes:[FFTextAttributes]())
```