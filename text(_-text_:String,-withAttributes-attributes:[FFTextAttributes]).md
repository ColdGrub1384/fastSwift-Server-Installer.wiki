text(_ text_:String, withAttributes attributes:[FFTextAttributes]) is a static function of FFKit that returns HTML code from text and FFTextAttributes.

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