# Buttons

Textboxes have `x`, `y`, `w`, `h`, `padding`, `fSize`, `text`, `name`, `isClicked`, `isHighlighted`.

* `x` and `y` are the position
* `w` and `h` are for the size, however, these parameters will be automatically defined and are not meant to be set up by the user of the module, the `Setup` function will handle this, it is wrote as it is here:
![image](https://user-images.githubusercontent.com/57747851/170799107-83702c1d-738c-4da0-8eec-6cad37dbeb4e.png)
* `padding` is simply the gap, this once again is not typically needed to be changed by the user
* `fSize` is how big the font is
* `text` is simply what the button says
* `name` is useful for getting a reference to the element later on in the code and can be used for checking values
* `isClicked` is for whether the button is clicked, this is not meant to be defined by the user of UIManager and is simply for reading the value. When the button is clicked it will go gray
* `isHighlighted` isHighlighted is when the user hovers over the button, this is not meant to be defined by the user of UIManager and is simply for reading the value. When the button is hovered over it will go light gray

The Button has only one function, and that is the `Setup()` function (Not used by the person handling the UIManager, the UIManager will automatically call that function by itself).

An example of getting a reference would be as so:

```lua
require 'iterators'
require 'raylib'
require 'gui'

InitWindow(1920, 1080, "Reference example")

UIManager:AddElement("Button", "A-Random-Button", 16, 16, 4, 66, "A Button!")

while not WindowShouldClose() do
  UIManager:UpdateElements()

  if UIManager:GetButton("A-Random-Button").isClicked then
    print("The button is being clicked!")
  end

  BeginDrawing()
    ClearBackground(WHITE)

    UIManager:DrawElements()
  EndDrawing()
end

CloseWindow()
```

This code will output `The button is being clicked!` for every frame the button is being clicked in the console.

## A quick note

The button **requires** `UIManager:UpdateElements()` to run every frame, some elements do not need this as they are static elements