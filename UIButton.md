UIButton draws a UIBGImg that changes when hovered over or clicked. If clicked will change the current menu to the one specified.

####Constructor
|Name|Description|
|---|---|
|`UIButton(Positioning p, Origin o, Alignment al, Point pos, ButtonData standard, ButtonData _hover, string target, bool activateonrelease, ButtonData _click)`|Constructs the object.|

|Parameter|Description|
|---|---|
|p|Whether the position and size are specified in pixels or percent.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UIButton (0, 0) is.|
|pos|Position of the UIButton relative to (0, 0).|
|standard|The ButtonData that will be displayed normally|
|_hover|The ButtonData that will be displayed when the button is hovered over with the mouse.|
|target|The menu that will be switched to on click.|
|activateonrelease|Triggers button click when mouse button is released instead of when it's depressed. Must have _click not empty|
|_click|The ButtonData that will be displayed while the mouse is depressed while hovering. To be seen activateonrelease must be set to true.|

######Constructor-Errors
|Error|Mode|Cause|
|---|---|---|
|You need to assign a click state to use activateonrelease.|Debug, activateonrelease will be set false in release mode.|ButtonData _click has some null values and can't be drawn. Set those values to a non null value.|

####Update
|Name|Description|
|---|---|
|string Update(MouseState m, GameTime gt)|Updates the object.|

|Parameter|Description|
|---|---|
|m|MouseState with position and button states.|
|gt|GameTime.|

####Draw
|Name|Description|
|---|---|
|`Draw(SpriteBatch sb, Viewport v)`|Draws the object. Is called by the UIBase that contains the object.|

|Parameter|Description|
|---|---|
|sb|The spritebatch the object will be drawn to.|
|v|The graphics.graphicsdevice.Viewport that specifies the resolution.|

####Example:
```C#
new UIButton(
    UIControl.Positioning.Relative,
    UIControl.Origin.BottomCenter,
    UIControl.Alignment.BottomCenter,
    new Point(0, -10),
    new ButtonData(
        Content.Load<Texture2D>("testimg"),
        "Play",
        Content.Load<SpriteFont>("testfont"),
        Color.Green
    ),
    new ButtonData(
        Content.Load<Texture2D>("testimg"),
        "Play",
        Content.Load<SpriteFont>("testfont"),
        Color.Red
    ),
    "none",
    true,
    new ButtonData(
        Content.Load<Texture2D>("testimg"),
        "Play",
        Content.Load<SpriteFont>("testfont"),
        Color.PaleGoldenrod
    )
)
```