This is a very useful feature of `SwiftGUI` I really miss in `PySimpleGUI`.

Don't get me wrong, the event-loop-system is great for smaller windows, but for bigger GUIs, you don't want to set and handle each and every key separately.
Every event needs its own entry inside the giant event-loop and everything gets real messy.

Example: You'd like to create an input-field with a small button on the side that clears the input.
The only purpose of the button is to clear the input, yet it enlarges the event-loop.

The solution: Define the action (function) to do when creating the element, using event-functions.

# Basic concept

When creating elements, or binding events, you not only have the option to bind a key, but also a function (or multiple functions) that should be called when the event is thrown.
**You do not need to define a key if you define at least one event-function.**

Let's create a button that prints "hello world" to the console when pressed:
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
                lambda :print("Hello World"),
                lambda :print("Another key-function!"),
            ]
        )
```
