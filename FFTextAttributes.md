FFTextAttributes is an enumeration of type String that contains CSS classes to print it in fastSwift terminal that supports colours with HTML.

```swift
    enum FFTextAttributes:String {
	case bold = "bold"
	case dim = "dim"
	case underlined = "underlined"
	case inverted = "inverted"
	case hidden = "hidden"
	case `default` = "default"
	case black = "black"
	case red = "red"
	case green = "green"
	case yellow = "yellow"
	case blue = "blue"
	case magenta = "magenta"
	case cyan = "cyan"
	case lightGray = "lightGray"
	case darkGray = "darkGray"
	case defaultBak = "defaultBak"
	case blackBak = "blackBak"
        case redBak = "redBak"
        case greenBak = "greenBak"
        case yellowBak = "yellowBak"
        case blueBak = "blueBak"
        case magentaBak = "magentaBak"
        case cyanBak = "cyanBak"
        case lightGrayBak = "lightGrayBak"
        case darkGrayBak = "darkGrayBak"
	case whiteBak = "whiteBak"
    }

```

fastSwift terminal.html: 
```html
<meta charset="UTF-8">

<style>
    
    html *
    {
        font-size: 14px !important;
        color: $TEXTCOLOR;
        font-family: Menlo !important;
    }
    
    .bold {
        font-weight:bold
    }
    
    .dim {
        color: #696969
    }
    
    .underlined {
        text-decoration: underline
    }
    
    .inverted {
        background-color: $TEXTCOLOR;
        color: $BACKGROUNDCOLOR;
    }
    
    .hidden {
        color: $TEXTCOLOR;
        background-color: $TEXTCOLOR;
    }
    
    .default {
        color: $TEXTCOLOR
    }
    
    .black {
        color: black
    }
    
    .red {
        color: red
    }
    
    .green {
        color: green
    }
    
    .yellow {
        color: yellow
    }
    
    .blue {
        color: blue
    }
    
    .magenta {
        color: magenta
    }
    
    .cyan {
        color: cyan
    }
    
    .lightGray {
        color: lightGray
    }
    
    .darkGray {
        color: darkGray
    }
    
    .white {
        color: white
    }
    
    
    
    
    .defaultBak {
        color: $TEXTCOLOR
    }
    
    .blackBak {
        color: $TEXTCOLOR;
        background-color: black;
    }
    
    .redBak {
        color: $TEXTCOLOR;
        background-color: red;
    }
    
    .greenBak {
        color: $TEXTCOLOR;
        background-color: green;
    }
    
    .yellowBak {
        color: $TEXTCOLOR;
        background-color: yellow;
    }
    
    .blueBak {
        color: $TEXTCOLOR;
        background-color: blue;
    }
    
    .magentaBak {
        color: $TEXTCOLOR;
        background-color: magenta;
    }
    
    .cyanBak {
        color: $TEXTCOLOR;
        background-color: cyan;
    }
    
    .lightGrayBak {
        color: $TEXTCOLOR;
        background-color: lightGray;
    }
    
    .darkGrayBak {
        color: $TEXTCOLOR;
        background-color: darkGray;
    }
    
    .whiteBak {
        color: $TEXTCOLOR;
        background-color: white;
    }
    
</style>

```