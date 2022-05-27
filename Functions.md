# UIManager functions

* `UIManager:ClearElements()` will simply remove all elements from the screen
* `UIManager:UpdateElements()` will make all of the dynamic elements keep up to date
* `UIManager:DrawElements()` will simply draw all of the elements to the screen
* `UIManager:AddElement(uiType: string, uiName: string, uiX: cint, uiY, cint, uiPadding: cint, uiFSize: cint, uiText: string)` will add an element with the inputted parameters (check the rest of the wiki for definitions on how to add those elements with this function)
* `UIManager:RenameElement(uiType: string, oldName: stirng, newName: string)` this will take an elements old name and change it to a new name, `uiType` is required to find the element it can be filled in with statements such as `Button` or `TextBox` e.t.c.
* `UIManager:GetButton(name: string)` will simply get a Button by its name
* `UIManager:GetTextBox(name: string)` will simply get a TextBox by its name
* `UIManger:DeleteElement(uiType: string, name: string)` will simply delete an element by its name and type. `uiType` can be filled with values such as `Button` or `TextBox` e.t.c.