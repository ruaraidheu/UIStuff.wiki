ButtonData is struct that contains a data that can be used to construct a button state.

####ButtonData
|Name|Description|
|---|---|
|`ButtonData(Texture2D _t, string _s, SpriteFont _f, Color _c)`|Constructs the object.|

|Parameter|Description|
|---|---|
|_t|The Texture2D that is the button background.|
|_s|The text of the button.|
|_f|The font the text is written in.|
|_c|The colour the text is written in.|

####Empty
|Name|Description|
|---|---|
|`ButtonData Empty`|Returns a ButtonData with all the values set to null except colour which is white.|

####Example:
```C#
new ButtonData(Content.Load<Texture2D>("img"), "Say Something.", Content.Load<SpriteFont>("somefont"), Color.AquaMarine);
ButtonData.Empty;
```