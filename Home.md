Welcome to the nelua-ui-manager wiki!

# Setup

The module requires `iterators` and `raylib` (Raylib will need to be built either statically or shared on the system, a guide for that is included in https://raylib.com

The general top of your file will most likely look like this 

```lua
require 'iterators'
require 'raylib'
require 'gui'
```

This will make the UI Manager initialise correctly.

You will also want to initialise a window and set a target FPS, an example of this is as follows:

```lua
InitWindow(1920, 1080, "Window")

SetTargetFPS(60)
```

You will also want to make some elements such as a textbox this is down as follows:

```lua
UIManager:AddElement("TextBox", "Demo Textbox", 16, 16, 4, 66, "This is a textbox!")
```

* `"TextBox"` Tells the UIManager you want to make the type TextBox,
* `"Demo TextBox"` Can be used for a search operation later on in the code, it is the name of the element (further explained later on),
* `"16, 16"` Is the X and Y coordinates, this is for positioning the element
* `"4"` Is the padding for the element (It can typically be ignored),
* `"66"` Is the font size, this is how big the text will be, the border of the element will adapt to what the font size is,
* `"This is a textbox!"` Is the text itself, this will simply say that text on the screen.

More in depth information (such as why you want an element name) is in the other files in the Wiki, please locate them on the right if you would like to find out what they do.