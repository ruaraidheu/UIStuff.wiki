A UIBase contains controls and other data needed for a menu.

####Constructor
|Name|Description|
|---|---|
|`UIBase(string _name, Type _t, Overlaytype _overlay, bool showmouse, float secondstochange, string timetarget, params UIControl[] controls)`|Constructs the object.|

|Parameter|Description|
|---|---|
|_name|The name of the menu. It is referenced by this name.|
|_t|How it will be displayed. Over is fullscreen, partial is not implemented, and world is not implemented.|
|_overlay|What type of menu it is, will be returned in Update and Draw of controller that contains it.|
|showmouse|Whether the mouse is displayed while in this menu.|
|secondstochange|Time in seconds in which the menu will switch to the menu specified in timetarget. Set to 0 to disable.|
|timetarget|The menu that will be switched to when the timer has elapsed. Set to null to disable.|
|controls|The list of controls to be displayed in this menu.|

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
|`Draw(SpriteBatch sb, Viewport v)`|Draws the object. Is called by the UIController that contains the object.|

|Parameter|Description|
|---|---|
|sb|The spritebatch the object will be drawn to.|
|v|The graphics.graphicsdevice.Viewport that specifies the resolution.|

####Example:
```C#
new UIBase(
    "testmenu", 
    Type.over, 
    Overlaytype.Menu, 
    true, 
    0,
    null,
    new UIButton(UIControl.Positioning.Relative, UIControl.Origin.BottomCenter, UIControl.Alignment.BottomCenter, new Point(0, -10), new ButtonData( Content.Load<Texture2D>("testimg"), "Play", Content.Load<SpriteFont>("testfont"), Color.Green ), new ButtonData( Content.Load<Texture2D>("testimg"), "Play", Content.Load<SpriteFont>("testfont"), Color.Red), "none", true, new ButtonData( Content.Load<Texture2D>("testimg"), "Play", Content.Load<SpriteFont>("testfont"), Color.PaleGoldenrod ))
)
```