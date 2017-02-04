UIText draws text to the menu via a SpriteFont.

####Constructor
|Name|Description|
|---|---|
|`UIText(Positioning p, Origin o, Alignment al, Point pos, Texture2D img, string txt, SpriteFont font, Color col)`|Constructs the object.|

|Parameter|Description|
|---|---|
|p|Whether the position is specified in pixels or percent.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UIImage (0, 0) is.|
|pos|Position of the UIImage relative to (0, 0).|
|txt|The text that will be drawn.|
|font|The font it will drawn in.|
|col|Sets the colour of the text.|  
*Size is specified by the font, scaling may be added in future.

####Draw
|Name|Description|
|---|---|
|`Draw(SpriteBatch sb, Viewport v)`|Draws the object. Is called by the UIBase that contains the object.|
|`Draw(SpriteBatch sb, Viewport v, Point parent)`|Draws the object. Is called from UIBGText that contains the object.|

|Parameter|Description|
|---|---|
|sb|The spritebatch the object will be drawn to.|
|v|The graphics.graphicsdevice.Viewport that specifies the resolution.|
|parent|Gets added to the position to offset the text. Generally used by parent objects so it is positioned relative to them.|

####Changetext
|Name|Description|
|---|---|
|`Changetext(string s)`|Updates the text.|
|`Changetext(string s, Color col)`|Updates the text and colour.|
|`Changetext(string s, Color col, Spritebatch font)`|Updates the text, colour, and font.|

|Parameter|Description|
|---|---|
|s|New text that will be displayed.|
|col|New color the text will be displayed in.|
|font|New font the text will be displayed in.|

####Example:
```C#
new UIText(
    UIControl.Positioning.Relative,
    UIControl.Origin.TopCenter,
    UIControl.Alignment.MiddleCenter,
    new Point(0, 10),
    "[Insert text here!]",
    Content.Load<SpriteFont>("examplefont"),
    Color.Red
)
```