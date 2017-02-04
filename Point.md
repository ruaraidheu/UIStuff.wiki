Point is struct that contains position data.

###Point
|Name|Description|
|---|---|
|`Point(float _x, float _y)`|Constructs the object.|
|`Point(Vector2 v)`|Constructs the object from the X and Y  values of a Vector2.|
|`Point(float s)`|Constructs the object setting both values to s.|

|Parameter|Description|
|---|---|
|_x|The x value.|
|_y|The y value.|
|v|The Vector2 it strips values from.|
|s|The single value it uses to populate both x and y.|


####GetVector
|Name|Description|
|---|---|
|`Vector2 GetVector()`|Returns a Vector2 with all the x and y values.|


####GetRectangle
|Name|Description|
|---|---|
|`Rectangle GetRectangle(Size s)`|Creates a Rectangle using the positional data from the struct and the size data from the parameter.|

####Zero
|Name|Description|
|---|---|
|`Point Zero`|Returns a Point with all the values set to 0.|

####Example:
```C#
new Point(4, 7);
```