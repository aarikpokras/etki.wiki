The shape module allows the user to create simple 2D shapes like a circle or rectangle.

Currently, the shapes include:
* Circles
* Rectangles
* Rounded rectangles

## Importing and usage
The most convenient way to import shapes is to import it with a simple alias. With etki in your working directory, use:
```py
import etki.shp as shp
```
To create shapes with the above alias, use:
```py
shp.shape(params)
```
Replacing `shape` with the name of the shape and `params` with the parameters.
## `rect`
Creates a rectangle.
```py
class Rect(x, y, width, height, *, color='black', fill=True, borderradius=0)
```
The origin for this shape is the bottom-left.
|Argument|Purpose|Type|Note|
|--|--|--|--|
|`x`|Sets how far from the left the rect is|int|
|`y`|Sets how far from the bottom the rect is|int|
|`width`|Sets how wide the rect is|int|
|`height`|Sets how tall the rect is|int|
|`color`|Sets the color of the rect|str|Optional|
|`fill`|Sets whether `color` is the border color (False) or the fill color (True)|bool|Optional|
|`borderradius`|Sets the roundness of the corners of the rect. Also adds 0.1 units of padding|int|Optional
## `circle`
Creates a circle.
```py
class Circle(x, y, radius, *, color='black', fill=True)
```
The origin of this shape is the center.
|Argument|Purpose|Type|Note|
|--|--|--|--|
|`x`|Sets how far from the left the circle is|int|
|`y`|Sets how far from the bottom the circle is|int|
|`radius`|Sets how wide the circle is from the center|int|
|`color`|Sets the color of the circle|str|Optional|
|`fill`|Sets whether `color` is the border color (False) or the fill color (True)|bool|Optional|