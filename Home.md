## Importing
### Importing specific modules (recommended)
To avoid bugs like two plot windows, you should import the specific modules that you will use.
|Action|Module|
|--|--|
|Make a shape (rectangle, etc.)|`etki.shp`|
|Make a text label|`etki.txt`|
|Make a line|`etki.plot`|

You must import these modules individually, e.g.:<br />
If I was drawing a circle and a text label, I would do the following:
```py
import etki.shp # For the circle
import etki.txt # For the label
```

### Importing all modules (Likely to cause bugs)
To import ETkI, with etki in your working directory, use:
```py
from etki import *
```

<!-- Add guide for how to use docs - class sig -->