UIController manages all of the menus (UIBase) contained in it, allowing easy switching between them.

####Constructor
|Name|Description|
|---|---|
|`UIController(Game _game, bool mouseingame)`|Constructs the object.|

|Parameter|Description|
|---|---|
|_game|The game1 it is run in so it can perform operations such as exiting and controlling mouse visibility.|
|mouseingame|Whether the mouse is shown when the menu isn't displayed this can be changed using an overload of Update.|

####Add
|Name|Description|
|---|---|
|Add(UIBase uib)|Adds a menu to the controller.|

######Add-Errors
|Error|Mode|Cause|
|---|---|---|
|Name of new UIBase is the same as one already in use: [name]|Debug, UIBase will not be added in release mode.|The name of the UIBase you are adding is the same as one already in the controller. Default UIBases are "none" and "exit".|

####Visible
|Name|Description|
|---|---|
|Visible(bool b)|Sets visibility and functionality of menu.|

####GetColor
|Name|Description|
|---|---|
|Texture2D GetColor(Color c)|Gets a one pixel Texture2D of specified color.|

|Parameter|Description|
|---|---|
|gt|GameTime.|
|c|Color the texture will be.|

####Update
|Name|Description|
|---|---|
|UIBase.Overlaytype Update(GameTime gt)|Updates the object.|
|UIBase.Overlaytype Update(GameTime gt, bool mouseingame)|Updates the object.|

|Parameter|Description|
|---|---|
|gt|GameTime.|
|mouseingame|Sets visibility of mouse when menu not shown.|

####Draw
|Name|Description|
|---|---|
|`UIBase.Overlaytype Draw(SpriteBatch sb)`|Draws the object. Is called by the UIBase that contains the object.|

|Parameter|Description|
|---|---|
|sb|The spritebatch the object will be drawn to.|

####Switchto
|Name|Description|
|---|---|
|Switchto(string s)|Switches the current menu to the one specified. "none" hides the menu, "exit" closes the application.|
|Switchto(int i)|Switches the current menu the one specified. "none" is 0, "exit" is 1, added menus continue in the order they were added.|

|Parameter|Description|
|---|---|
|s|Text ID of the menu.|
|i|Numerical ID of the menu.|

######Switchto-Errors
|Error|Mode|Cause|
|---|---|---|
|No menu by that name exists|Debug|The name of the UIBase you are switching to doesn't exist.|

####Example:
```C#
new UIController(
    this,
    false
)
```