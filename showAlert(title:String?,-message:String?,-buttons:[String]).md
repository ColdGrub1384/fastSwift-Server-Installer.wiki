showAlert(title:String?, message:String?, buttons:[String]) is a static function of FFKit that prints html tags to tell to fastSwift to show an alert from title, message, and buttons.
Buttons are strings, so when an alert is shown and a readLine is called, the alert sends the button click name to the program, so the readLine value is the button clicked.

```swift
    static func showAlert(title:String?, message:String?, buttons:[String]) {
	if buttons.count == 0 {
	    return print("Error: No buttons for alert!")
	}

	var alert = "<showAlert>"
	if title != nil {
	    alert += "<title>\(title!)</title>"
	}

	if message != nil {
	    alert += "<message>\(message!)</message>"
	}
		
	alert += "<buttons>"
	
	var index = 0
	for button in buttons {
	    alert += button
	    if buttons.count > index+1 {
	        alert += "<bt>;"
	    }

	    index += 1
	}
 
	alert += "</buttons></showAlert>"

	return print(alert)
    }
```

```swift
let _ = readLine()!
FFKit.showAlert(title:String(), message:String(), buttons:[String]())
```