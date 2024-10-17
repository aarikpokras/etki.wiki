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
shp.Shape(args)
```
Replacing `Shape` with the name of the shape and `args` with the arguments.
## `Rect`
Creates a rectangle.
```py
class Rect(x, y, width, height, *, color='black', fill=True, borderradius=0)
```
The origin for this shape is the bottom-left.
|Argument|Purpose|Type|Note|
|--|--|--|--|
|`x`|Sets how far from the left the Rect is|float|
|`y`|Sets how far from the bottom the Rect is|float|
|`width`|Sets how wide the Rect is|float|
|`height`|Sets how tall the Rect is|float|
|`color`|Sets the color of the Rect|str|Optional|
|`fill`|Sets whether `color` is the border color (False) or the fill color (True)|bool|Optional|
|`borderradius`|Sets the roundness of the corners of the rect. Also adds 0.1 units of padding|float|Optional
## `Circle`
Creates a circle.
```py
class Circle(x, y, radius, *, color='black', fill=True)
```
The origin of this shape is the center.
|Argument|Purpose|Type|Note|
|--|--|--|--|
|`x`|Sets how far from the left the Circle is|float|
|`y`|Sets how far from the bottom the Circle is|float|
|`radius`|Sets how wide the Circle is from the center|float|
|`color`|Sets the color of the Circle|str|Optional|
|`fill`|Sets whether `color` is the border color (False) or the fill color (True)|bool|Optional|