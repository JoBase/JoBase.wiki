This class is for managing sets of numbers.
It behaves a bit like a Python list or tuple.
An instance is usually returned when accessing the attribute of a JoBase object, like `window.size`.
It is also used as the return value for colours and positions.

### Instancing

This class is private, it cannot be instanced by a JoBase user.

### Output

The string output of a vector looks like a tuple.
This is useful for visualising its contents.

```py
window.size = 640, 480
print(window.size) # (640, 480)
```

### Properties

The attribute names of vectors may vary.
Positions and sizes contain the attributes `x` and `y`.
Colours contain the attributes `r`, `g`, `b` and `a`.

```py
window.size.x = 1920
window.size.y = 1080

print(window.size) # (1920, 1080)
```

Alternatively, a vector can be indexed.
An error is raised when you try to access an index that is out of range.
Item assignment is not supported yet.

```py
window.size = 200, 100
print(window.size[0]) # 200
```

<!-- ```py
window.size[0] += 100
window.size[1] += 100

window.size[2] += 100 # Error
``` -->

### Features

This class is iterable, which means it can be looped over.

```py
print(window.size.length) # 2

for i in window.size:
    # runs twice
```

This class also supports comparisons with common operators.

| | |
| - | - |
| == | equal |
| != | not equal |
| > | greater than |
| < | less than |
| >= | greater than or equal |
| <= | less than or equal |

You can compare two vectors or a vector and a number.
When a number is compared, an average value is taken from the vector. 

```py
rect_1 = Rectangle()
rect_2 = Rectangle()

rect_1.size = 100, 100
rect_2.size = 200, 200

print(rect_1.size == rect_2.size) # False
print(rect_1.size < rect_2.size) # True
print(rect_1.size == 100) # True
```

You can also use the following arithmetic operators.

| | |
| - | - |
| + | add |
| \- | subtract |
| * | multiply |
| / | divide |

It doesn't do anything special, it just provides a way to write cleaner code.

```py
window.size = 640, 480
print(window.size + 2) # (642, 482)
```

### Writing

Attributes that return a vector when read (like `window.size`) accept different values when being written to.
You can pass a number, tuple, list or another vector when setting one of these properties.

```py
window.size = [300, 100]
print(window.size) # (300, 100)

window.size = 200
print(window.size) # (200, 200)
```
