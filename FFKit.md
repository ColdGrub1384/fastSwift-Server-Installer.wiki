The FFKit class is the main class of FFKit auto imported library that has statics variables and functions.

```swift
class FFKit {

	static var uuid: String {
        	return URL(fileURLWithPath:FileManager.default.currentDirectoryPath).lastPathComponent
	}

	static func readPass() -> String? {
		print("<span class='hidden'>🔑", terminator:"")
		let value = readLine()
		print("</span>", terminator:"")
		return value
	}

	static func text(_ text_:String, withAttributes attributes:[FFTextAttributes]) -> String {
		var attributes_ = [String]()
	
		for attribute in attributes {
			attributes_.append(attribute.rawValue)
		}
		
		return "<span class='\(attributes_.joined(separator: " "))'>\(text_)</span>"
	} 
	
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
	

	static func clearShell() {
		print("Program output")
	}

	static func downloadExec() {
		print("DownloadBinaryFileNowInCurrentVC")
		system("pause ''")
	}

	static func showAI() {
		print("Show activity")
	}

	static func hideAI() {
		print("Hide activity")
	}

	static func createAppDir() {
        	if !FileManager.default.fileExists(atPath: FFKit.appDir) {
            		system("mkdir \(FFKit.appDir)")
        	}
    	}
    
    	static var appDir: String {
        	return "/home/swiftexec/.db/\(FFKit.uuid)/"
    	}
    
    	static func contentsOf(dir path:String) -> [String] {
        	var files = [String]()
        	if FileManager.default.fileExists(atPath: path) {
            		for file in try! FileManager.default.contentsOfDirectory(atPath: FFKit.appDir) {
                		files.append(appDir+"/"+file)
            		}
       		}
        
        	return files
    	}
    
    	static func contentsOf(file path:String) -> Data? {
        	return FileManager.default.contents(atPath: path)
    	}
    
    	static func create(dir path: String) {
        	system("mkdir '\(path)'")
    	}
    
    	static func create(file path: String) {
        	system("touch '\(path)'")
    	}
    
    	static func remove(item path: String) {
        	system("rm -rf '\(path)'")
    	}
    
    	static func write(text: String, toFile file:String, append: Bool) throws {
        	try text.write(to: URL(fileURLWithPath:file), atomically: append, encoding: String.Encoding.utf8)
    	}


}
```