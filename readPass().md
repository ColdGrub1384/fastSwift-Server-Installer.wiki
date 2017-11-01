readPass() is a static function in FFKit class that return the user entered text as a password.
After the user puts the password, the password will be hidden with the same background colour as the text colour and with a 🔑 emoji:

![Password](http://coldg.ddns.net/files/Public/password.png)

```swift
    static func readPass() -> String? {
        print("<span class='hidden'>🔑", terminator:"")
	let value = readLine()
	print("</span>", terminator:"")
	return value
    }
```

```swift
    let _ = readPass()
```