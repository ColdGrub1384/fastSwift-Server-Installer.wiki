showAlert(title:String?, message:String?, buttons:[String]) is a static function of FFKit that prints html tags to tell to fastSwift to show an alert from title, message, and buttons.
Buttons are strings, so when an alert is shown and a readLine is called, the alert sends the button click name to the program, so the readLine value is the button clicked.

```swift
    static func showAlert(title:String?, message:String?, buttons:[String]) {
        if buttons.count == 0 {
	    return print("Error: No buttons for alert!")
	}

	var alert = "&lt;showAlert&gt;"
	if title != nil {
	    alert += "&lt;title&gt;\(title!)&lt;/title&gt;"
	}

	if message != nil {
	    alert += "&lt;message&gt;\(message!)&lt;/message&gt;"
	}
		
	alert += "&lt;buttons&gt;"
	
	var index = 0
	for button in buttons {
  	    alert += button
	    if buttons.count > index+1 {
		alert += "&lt;bt&gt;"
	    }

		index += 1
	    }

	    alert += "&lt;/buttons&gt;&lt;/showAlert&gt;"

	return print(alert)
    } 
```

```swift
let _ = readLine()!
FFKit.showAlert(title:String(), message:String(), buttons:[String]())
```