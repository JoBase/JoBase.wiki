This class represents the JoBase window.
The guide below will explain it can be customised.

### Instancing

While you cannot create a new instance of this class, you can re-initialise it with new values.
For example, we can reset the caption, the dimensions and colour in a single line.

```py
window.__init__("New Caption", 200, 200, BLACK)
```

Of course, you could just write the following.

```py
window.caption = "New Caption"
window.size = 200, 200
window.color = BLACK
```

### Vectors

The window size and colour are represented by vectors.
This means that you can change them with a small amount of code.

```py
window.size = 1920, 1080
window.color = 0.5, 0.8, 1
```

Alternatively, you can set the attributes individually.

```py
window.size.x = 1920
window.size.y = 1980

window.color.r = 0.5
window.color.g = 0.8
window.color.b = 1
```

It is much easier, though, to use the separately named attributes.

```py
window.width = 1920
window.height = 1980

window.red = 0.5
window.green = 0.8
window.blue = 1
```

You can learn more about vectors on the [[Vector | Vector]] page of this wiki.

### Customising

The window contains certain properties that can be toggled.
For example you can prevent the resizing of the window.

```py
window.resizable = False
```

And you can remove the window decorations.

```py
window.decorated = False
```

The window also supports a set of useful methods.
When you want the program to end, you can close the window.

```py
window.close()
```

You can also choose to maximise or minimise the window.

```py
window.maximize()
window.minimize()
```

If you want to return the window to its normal state (from maximised or minimised), you can run the `restore` method.
This method works even if the window was manually changed by the user.

```py
window.restore()
```

You can also give the window input focus by forcing it to the top.
Take care, this feature can be quite disruptive for the user.

```py
window.focus()
```