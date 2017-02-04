UIImage draws a Texture2D to the menu.

####Constructor
|Name|Description|
|---|---|
|UIImage(Positioning p, Origin o, Alignment al, Point pos, Size size, Texture2D img)|Constructs the object.|

|Parameter|Description|
|---|---|
|p|Whether the position and size are specified in pixels or percent. Square is the same as relative but preserves aspect ratio.|
|o|Where on the UIBase (0, 0) is.|
|al|Where on the UIImage (0, 0) is.|
|pos|Position of the UIImage relative to (0, 0).|
|size|Size of the UIImage.|
|img|The Texture2D that will be displayed.|

####Draw
|Name|Description|
|---|---|
|Draw Method: Draw(SpriteBatch sb, Viewport v)|Draws the object. Is called by the UIBase that contains the object.|

|Parameter|Description|
|---|---|
|sb|The spritebatch the object will be drawn to.|
|v|The graphics.graphicsdevice.Viewport that specifies the resolution.|

####Example:
```C#
new UIImage(
    //You may want to use square instead to maintain aspect ratio
    UIControl.Positioning.Relative,
    UIControl.Origin.TopLeft,
    UIControl.Alignment.TopLeft,
    new Point(0, 0),
    new Size(100, 100),
    Content.Load<Texture2D>("bgimg")
)
```