Size is struct that contains size data.

###Size
|Name|Description|
|---|---|
|`Size(float _width, float _height)`|Constructs the object.|
|`Size(Viewport v)`|Constructs the object from the Width and Height values of a Viewport.|
|`Size(Vector2 v)`|Constructs the object from the X and Y values of a Vector2.|
|`Size(float s)`|Constructs the object setting both values to s.|

|Parameter|Description|
|---|---|
|_width|The x value.|
|_height|The y value.|
|v|The Viewport it strips values from.|
|v|The Vector2 it strips values from.|
|s|The single value it uses to populate both x and y.|

####GetVector
|Name|Description|
|---|---|
|`Vector2 GetVector()`|Returns a Vector2 with all the width and height values.|

####Zero
|Name|Description|
|---|---|
|`Size Zero`|Returns a Size with all the values set to 0.|

####Example:
```C#
new Point(4, 7);
```