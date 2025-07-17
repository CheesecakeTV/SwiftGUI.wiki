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

**You can also add key-functions to custom events using `.bind_event` on the element.** (Remember this, it's important)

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

Example: Let's create an input-element that prints its value to the console after being changed:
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

Example: Let's change the inputs background-color depending on weather an input number is odd or even:
```py
### Global options ###
def change_if_value_is_even(val, elem):
    try:
        if int(val) % 2 == 0:   # Even
            elem.update(background_color = sg.Color.sea_green)
        else:
            elem.update(background_color=sg.Color.light_blue)
    except ValueError: # Not a number
        elem.update(background_color=sg.Color.orange)


### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            default_event=True,
            key_function=change_if_value_is_even,
        )
    ]
]
```
Try it yourself, it works perfectly.

The best part is, we can simply duplicate the input-element while preserving its functionality:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [sg.In(default_event=True,key_function=change_if_value_is_even)],
    [sg.In(default_event=True, key_function=change_if_value_is_even)],
    [sg.In(default_event=True, key_function=change_if_value_is_even)],
    [sg.In(default_event=True, key_function=change_if_value_is_even)],
    [sg.In(default_event=True, key_function=change_if_value_is_even)],
]
```
![image](https://github.com/user-attachments/assets/7e73035d-3fc1-42a9-bd49-b7150cfcdaad)

# Pre-made KeyFunctions

Some key-functions are pretty common (at least for me).
You will likely write them over and over again for different projects.

That's why `SwiftGUI` includes a bunch of common key-functions and "key-function-templates".

Every one of them has its own docstring, you can find them [here](https://github.com/CheesecakeTV/SwiftGUI/blob/c573a78ee0fa9ea5565a76556aeba9d930dc98f4/src/SwiftGUI/KeyFunctions.py).

Example: We can use a key-function to implement the example mentioned at the beginning of this tutorial.
Let's create an input-element that can be cleared by pressing a button:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            key="Input"
        ),
        sg.Button(
            "Clear",
            key_function=sg.KeyFunctions.set_value_to(elem_key="Input")
        )
    ]
]
```
If we look at `sg.KeyFunctions.set_value_to`, we can see, that it is a function returning another function.
The returned function is the actual key-function and looks like this:
```py
def temp(w):
    w[elem_key].value = new_value
```
Simple, yet elegant and very useful.

Get used to using key-functions, they are truly awesome.

By the way, I'm the most humble person in the world. Noone knows humble better than me.

# Chaining key-functions
Instead of a single key-function, you may pass a list (or any iterable) of multiple functions instead.
The functions will be called one after another.

**There is a nasty trap to this:** Values will only be refreshed, after all key-functions of an element are executed (for performance reasons).

So, if your first key_functions multiplies the value by 2 and the next one divides by 10, the multiplication will be lost (under certain conditions).

But there's hope! If your key_function returns anything but None, all values will be refreshed directly after execution.