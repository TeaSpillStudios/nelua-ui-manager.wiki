# Textboxes

Textboxes have `x`, `y`, `w`, `h`, `padding`, `fSize`, `name`, and `text`

* `x` and `y` are the position
* `w` and `h` are for the size, however, these parameters will be automatically defined and are not meant to be set up by the user of the module, the `Setup` function will handle this, it is wrote as it is here:
![image](https://user-images.githubusercontent.com/57747851/170798321-dc13d6df-2192-45d3-80a8-fb5f6b574faa.png)
* `padding` is simply the gap, this once again is not typically needed to be changed by the user
* `fSize` is how big the font is
* `name` is useful for getting a reference to the element later on in the code and can be used for checking values
* `text` is simply what the textbox says

The TextBox has only one function, and that is the `Setup()` function (Not used by the person handling the UIManager, the UIManager will automatically call that function by itself).

An example of getting a reference would be as so:

```lua
require 'iterators'
require 'raylib'
require 'gui'

InitWindow(1920, 1080, "Reference example")

UIManager:AddElement("TextBox", "A-Random-Text-Box", 16, 16, 4, 66, "A textbox!")

while not WindowShouldClose() do
  UIManager:UpdateElements()

  print(UIManager:GetButton("A-Random-Text-Box").text)

  BeginDrawing()
    ClearBackground(WHITE)

    UIManager:DrawElements()
  EndDrawing()
end

CloseWindow()
```

This code will output `A textbox!` ever frame in the console.

## A quick note

Please keep in mind, a TextBox will **not** explicitly need `UIManager:UpdateElements()` to ever be run, as they are static elements and are not live, however, a Button will require `UIManager:UpdateElements()`