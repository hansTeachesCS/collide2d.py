# Collide2D for Processing.py (corrected)

Copy-paste collision functions for Processing.py, built for CS4All NYC's [ICM 2.0 in Python](https://cs4all-icm.gitbook.io/py-intro-to-computational-media-2.0) curriculum and tested for use in Pickcode.

Every function takes coordinates and sizes and returns `True` if the shapes are touching and `False` if they are not.

This is a corrected version of [cmorgantywls/collidewithprocessingpy](https://github.com/cmorgantywls/collidewithprocessingpy). The point, circle and rectangle functions are unchanged. `collideLineCircle` and `collideLineLine` are fixed. See [What changed](#what-changed).

## Credits

- **Original Processing.py port:** [cmorgantywls/collidewithprocessingpy](https://github.com/cmorgantywls/collidewithprocessingpy)
- **Based on:** [Ben Moren's p5.collide2D](https://github.com/bmoren/p5.collide2D)
- **The math behind it:** [Jeffrey Thompson's Collision Detection](https://www.jeffreythompson.org/collision-detection/), a free online book that explains every algorithm step by step. Start there to understand how any of these functions work.

## How to use it

**Option 1: a separate file.** Add `collide2d.py` to your project next to your sketch, then import it:

```python
from processing import *
from collide2d import *
```

**Option 2: paste what you need.** Copy only the functions you use into your sketch, above `setup()`. Most projects need one or two.

## Functions

| Function | Checks |
|---|---|
| [`collidePointPoint`](#point-point) | point and point |
| [`collidePointCircle`](#point-circle) | point and circle |
| [`collideCircleCircle`](#circle-circle) | circle and circle |
| [`collidePointRect`](#point-rectangle) | point and rectangle |
| [`collideRectRect`](#rectangle-rectangle) | rectangle and rectangle |
| [`collideCircRect`](#circle-rectangle) | circle and rectangle |
| [`collideLinePoint`](#line-point) | line and point |
| [`collideLineCircle`](#line-circle) | line and circle |
| [`collideLineLine`](#line-line) | line and line |
| [`collideLineRect`](#line-rectangle) | line and rectangle |
| [`collidePointTriangle`](#point-triangle) | point and triangle |

Every example below is a complete Pickcode sketch. The background turns black when the shapes touch.

### Point Point

`collidePointPoint(x1, y1, x2, y2)`

Returns `True` if the two points are at exactly the same spot.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    point(200, 200)
    if collidePointPoint(200, 200, mouseX, mouseY):
        background(0)

draw = draw
run()
```

### Point Circle

`collidePointCircle(pointX, pointY, circX, circY, diameter)`

Returns `True` if the point is inside or on the circle. Circles only, not ovals.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    ellipse(200, 200, 100, 100)
    if collidePointCircle(mouseX, mouseY, 200, 200, 100):
        background(0)

draw = draw
run()
```

### Circle Circle

`collideCircleCircle(circ1x, circ1y, circ1d, circ2x, circ2y, circ2d)`

Returns `True` if the two circles overlap or touch. Circles only, not ovals.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    ellipse(mouseX, mouseY, 10, 10)
    ellipse(200, 200, 100, 100)
    if collideCircleCircle(mouseX, mouseY, 10, 200, 200, 100):
        background(0)

draw = draw
run()
```

### Point Rectangle

`collidePointRect(pX, pY, rX, rY, rW, rH)`

Returns `True` if the point is inside the rectangle. Points exactly on the edge count as inside. This is the function to use for buttons and color swatches: `collidePointRect(mouseX, mouseY, x, y, w, h)`.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    rect(200, 200, 100, 100)
    if collidePointRect(mouseX, mouseY, 200, 200, 100, 100):
        background(0)

draw = draw
run()
```

### Rectangle Rectangle

`collideRectRect(r1x, r1y, r1w, r1h, r2x, r2y, r2w, r2h)`

Returns `True` if the two rectangles overlap or touch.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    rect(mouseX, mouseY, 10, 10)
    rect(200, 200, 100, 100)
    if collideRectRect(mouseX, mouseY, 10, 10, 200, 200, 100, 100):
        background(0)

draw = draw
run()
```

### Circle Rectangle

`collideCircRect(cX, cY, cD, rX, rY, rW, rH)`

Returns `True` if the circle and rectangle overlap or touch. Circles only, not ovals.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    ellipse(mouseX, mouseY, 10, 10)
    rect(200, 200, 100, 100)
    if collideCircRect(mouseX, mouseY, 10, 200, 200, 100, 100):
        background(0)

draw = draw
run()
```

### Line Point

`collideLinePoint(x1, y1, x2, y2, px, py, buffer=0.1)`

Returns `True` if the point is on the line. `buffer` is optional and defaults to 0.1. A bigger buffer makes the line easier to touch but less exact.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    line(100, 200, 150, 200)
    if collideLinePoint(100, 200, 150, 200, mouseX, mouseY, 0.3):
        background(0)

draw = draw
run()
```

### Line Circle

`collideLineCircle(x1, y1, x2, y2, cX, cY, cD)`

Returns `True` if the line touches the circle. Circles only, not ovals.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    line(100, 200, 300, 200)
    ellipse(mouseX, mouseY, 30, 30)
    if collideLineCircle(100, 200, 300, 200, mouseX, mouseY, 30):
        background(0)

draw = draw
run()
```

### Line Line

`collideLineLine(x1, y1, x2, y2, x3, y3, x4, y4)`

Returns `True` if the two lines cross. Parallel lines return `False`, even when they lie on top of each other.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    line(100, 200, 300, 200)
    line(10, 10, mouseX, mouseY)
    if collideLineLine(100, 200, 300, 200, 10, 10, mouseX, mouseY):
        background(0)

draw = draw
run()
```

### Line Rectangle

`collideLineRect(x1, y1, x2, y2, rX, rY, rW, rH)`

Returns `True` if the line crosses any edge of the rectangle. A line that sits completely inside the rectangle without crossing an edge returns `False`.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    rect(150, 150, 100, 100)
    line(10, 10, mouseX, mouseY)
    if collideLineRect(10, 10, mouseX, mouseY, 150, 150, 100, 100):
        background(0)

draw = draw
run()
```

### Point Triangle

`collidePointTriangle(px, py, x1, y1, x2, y2, x3, y3)`

Returns `True` if the point is inside the triangle. It compares areas for an exact match, so it works with whole-number coordinates like `mouseX` and `mouseY` but can miss with decimals.

```python
from processing import *
from collide2d import *

def setup():
    size(400, 400)

def draw():
    background(220)
    triangle(200, 300, 250, 200, 310, 350)
    if collidePointTriangle(mouseX, mouseY, 200, 300, 250, 200, 310, 350):
        background(0)

draw = draw
run()
```

### Other shapes

For ovals, polygons and anything else, draw an imaginary circle or rectangle around the shape and check that instead. It won't be perfect, but it works for most student projects. Jeffrey Thompson's book has full algorithms for polygons if you need more precision.

## What changed

Compared with the original `collide2d.py`:

**`collideLineCircle`** had four bugs. It crashed on most calls and could report a hit when the line was nowhere near the circle.

| Line | Original | Fixed |
|---|---|---|
| Endpoint check | `collidePointCircle(x1, y2, ...)` | `collidePointCircle(x1, y1, ...)` |
| Dot product | `/ pow(len, 2)` (Python's built-in `len` function) | `/ pow(lineLen, 2)` |
| Closest point | `closestx` (undefined name) | `closestX` |
| Distance | `distY - closestY - cY` (no assignment) | `distY = closestY - cY` |

**`collideLineLine`** crashed with `ZeroDivisionError` when the two lines were parallel, which also broke `collideLineRect`. It now returns `False` for parallel lines. The p5.js version doesn't crash there because JavaScript returns infinity instead of stopping.

**README examples:** the Point Circle, Line Circle and Point Triangle examples in the original README called the wrong function names. The examples above are corrected.

## License

The collision math comes from Jeffrey Thompson's *Collision Detection*, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Share and adapt this code for noncommercial, educational use, with credit, under the same terms.
