UIBGText draws a UIImage to the menu with UIText centered in it.

####Constructor
|Name|Description|
|---|---|
|`UIBGText(Positioning p, Origin o, Alignment al, Point pos, Size size, Texture2D img, string txt, SpriteFont font, Color col, TAlign ta)`|Constructs the object.|

|Parameter|Description|
|---|---|
|p|Whether the position and size are specified in pixels or percent. Square is the same as relative but preserves aspect ratio.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UIBGText (0, 0) is.|
|pos|Position of the UIBGText relative to (0, 0).|
|size|Size of the UIBGText.|
|img|The Texture2D that will be displayed.|
|txt|The text that will be displayed|
|font|The font the text will be displayed in.|
|col|The colour the text will be displayed in.|
|ta|Alignment of the text.|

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
new UIBGText(
    //You may want to use square instead to maintain aspect ratio
    UIControl.Positioning.Relative,
    UIControl.Origin.TopLeft,
    UIControl.Alignment.TopLeft,
    new Point(0, 0),
    new Size(25, 25),
    Content.Load<Texture2D>("bgimg"),
    "Text goes here",
    Content.Load<SpriteFont>("examplefont"),
    Color.White,
    TAlign.Left
)
```