UIBGImg draws a UIText with a UIImage background the same size as the text to the menu.

####Constructor
|Name|Description|
|---|---|
|`UIBGImg(Positioning p, Origin o, Alignment al, Point pos, Texture2D img, string txt, SpriteFont font, Color col, int _margin = 0)`|Constructs the object. Margin is not implemented.|

|Parameter|Description|
|---|---|
|p|Whether the position and size are specified in pixels or percent.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UIBGImg (0, 0) is.|
|pos|Position of the UIBGImg relative to (0, 0).|
|img|The Texture2D that will be displayed.|
|txt|The text to be displayed.|
|font|The font the text will be displayed in.|
|col|The colour the font will be displayed in.|
|_margin|[Not Implemented] Makes the image bigger than the text by the specified margin all around.|

####ChangeImage
|Name|Description|
|---|---|
|`ChangeImage(Texture2D img)`|Changes the background image.|

|Parameter|Description|
|---|---|
|img|Image the background image will be changed to.|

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
new UIBGImg(
    UIControl.Positioning.Absolute,
    UIControl.Origin.MiddleCenter,
    UIControl.Alignment.MiddleCenter,
    new Point(0, 0),
    Content.Load<Texture2D>("bgimg"),
    "Text",
    Content.Load<SpriteFont>("fonty"),
    Color.PaleGoldenrod
)
```