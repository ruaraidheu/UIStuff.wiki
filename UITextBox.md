UITextBox is a control that allows text to be written in it.

####Constructor
|Name|Description|
|---|---|
|`UITextBox(Positioning p, Origin o, Alignment al, Point pos, Size size, Texture2D img, string txt, SpriteFont font, Color col, TAlign ta, bool select, int maxchar)`|Constructs the object.|

|Parameter|Description|
|---|---|
|p|Whether the position and size are specified in pixels or percent. Square is the same as relative but preserves aspect ratio.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UITextbox (0, 0) is.|
|pos|Position of the UITextBox relative to (0, 0).|
|size|Size of the UITextBox.|
|img|The Texture2D that will be displayed.|
|txt|The text that will be displayed|
|font|The font the text will be displayed in.|
|col|The colour the text will be displayed in.|
|ta|Alignment of the text.|
|select|Whether or not to require the textbox to be selected with the mouse before text can be typed in it.|
|maxchar|Maximum number of characters that can be typed.|

####Update
|Name|Description|
|---|---|
|string Update(MouseState m, GameTime gt)|Updates the object.|

|Parameter|Description|
|---|---|
|m|MouseState with position and button states.|
|gt|GameTime.|

####Example:
```C#
new UITextBox(
    //You may want to use square instead to maintain aspect ratio
    UIControl.Positioning.Relative,
    UIControl.Origin.TopLeft,
    UIControl.Alignment.TopLeft,
    new Point(0, 0),
    new Size(25, 25),
    controller.GetColor(Color.White),
    "Text goes here",
    Content.Load<SpriteFont>("examplefont"),
    Color.White,
    TAlign.Left,
    true
)
```