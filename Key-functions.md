This is a very useful feature of `SwiftGUI` I really miss in `PySimpleGUI`.

Don't get me wrong, the event-loop-system is great for smaller windows, but for bigger GUIs, you don't want to set and handle each and every key separately.
Every event needs its own entry inside the giant event-loop and everything gets real messy.

Example: You'd like to create an input-field with a small button on the side that clears the input.
The only purpose of the button is to clear the input, yet it enlarges the event-loop.

The solution: Define the action (function) to do when creating the element, using event-functions.

# Basic concept

When creating elements, or binding events, you not only have the option to bind a key, but also a function (or multiple functions) that should be called when the event is thrown.
**You do not need to define a key if you define at least one event-function.**

Example: Let's create a button that prints "hello world" to the console when pressed:
```py
import SwiftGUI as sg

### Global options ###

### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.Button(
            "Print hello World!",
            key_function=lambda :print("Hello World")
        )
    ]
]

w = sg.Window(layout)

### Additional configurations/actions ###

### Main loop ###
for e,v in w:
    ...

### After window was closed ###
```
That's all you need.
The main loop is still empty, yet the lambda-function is called when the button is pressed.

You can also add more than one key-function by putting them inside a list/tuple:
```py
sg.Button(
    "Print hello World!",
    key_function=[
        lambda: print("Hello World"),
        lambda: print("Another key-function!"),
    ]
)
```

# Parameters
This feature looks pretty basic so far.
The functions seem to only be able to do the exact same thing every call.

Here's the best part about key-functions:
You can "request" certain information about the GUI by using parameters.

If you create parameters with these names, they will be written accordingly:
- `w`     - Window (the window, called `w` in the template)
- `e`     - Event (Event-key, if you did define it, same as `e` of the template)
- `v`     - Values (All values as a dict, same as `v` of the template)
- `val`   - Value (Value of the event-element, same as `w[key].value` if you set a key)
- `elem`  - Element (Element that caused the event, same as `w[key]`, if you set a key)

Example: Let's create an input-element that prints its value to console after being changed:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            default_event=True,
            key_function=lambda val:print("New value:",val),
        )
    ]
]
```

