
# Getting started

This tutorial will help you create easy and very useful interfaces.

If you haven't already, install it using pip:
```bash
pip install swiftGUI
```

This library is simmilar to PySimpleGUI, but has a lot of different/additional features.
If you already know PySimpleGUI, this tutorial will be very easy.

# Basic template

For every GUI, you should use this template, until you know how to create your own one:
```py
import SwiftGUI as sg
from SwiftGUI import Color

### Global options ###


### Layout ###
layout:list[list[sg.BaseElement]] = [
    
]

w = sg.Window(layout)

### Additional configurations/actions ###


### Main loop ###
for e,v in w:
    ...

### After window was closed ###

```
You can find this template here: `Examples/Beginner-friendly/_template.py` (GitHub-Repo).

# Layout
The layout contains all elements to be shown inside the GUI.
As you might see, the typehint expects a "double-list", or lists inside a list.

Every "inner" list represents a row of elements.

E.g. two text-elements side-by-side:
```py
layout:list[list[sg.BaseElement]] = [
    [
        sg.Text("Hello"),
        sg.Text("World")
    ]
]
```
![image](https://github.com/user-attachments/assets/c4a4ef46-e5de-426c-8ab9-574ffdc74c0d)

Two text-elements vertically aligned:
```py
layout:list[list[sg.BaseElement]] = [
    [
        sg.Text("Hello"),
    ],[
        sg.Text("World"),
    ]
]
```
![image](https://github.com/user-attachments/assets/c138a178-1c0b-4c31-84f5-c23c667e2869)

Notice how every list inside the layout-list is its own row.

# Basic elements

There are a couple of elements you can choose from.

They each have a ton of options you can use to customize the element, but we will only focus on the common ones in this tutorial.

## Text
This element allows you to display some text inside your GUI (Who would have guessed...).
`sg.Text` is the actual class, but I would use its alias `sg.T`. Does the exact same thing.

Like most elements, texts have a lot of options to customize them.

Consider this example:
```py
layout:list[list[sg.BaseElement]] = [
    [
        sg.T(
            # \n is the newline-character and will add a line-break
            "I'm a text.\nI have a couple of options you should know about...",
            width=60,   # Reserve space for 30 characters long, no matter how long the text actually is
            background_color=sg.Color.gold,    # Background-color
            text_color=sg.Color.navy,  # Text/font-color

            fonttype=sg.font_windows.Comic_Sans_MS, # Who doesn't like comic-sans?
            fontsize=14,    # Size of the text
        )
    ]
]
```
It will generate this text:\
![image](https://github.com/user-attachments/assets/f12a6d55-e606-448c-9f5b-c70f6d51cf67)
As you can see, swiftGUI provides pre-made colors and fonts (only for windows atm). 

Preview all colors by calling `sg.preview_all_colors()`.\
You can also use custom colors, by either entering a hex-code (e.g.: `#FF0020`), or using the rgb-function (e.g.: `sg.rgb(255, 0, 32)`).

## Input
Inputs allow the user to enter one-lined texts into your GUI.
You may use the alias `sg.In` instead of `sg.Input`, it's the same thing.

You can reuse most of the options from `sg.Text`, since both elements display a text:
```py
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            text="This will be displayed in the beginning",
            width=60,   # Reserve space for 30 characters long, no matter how long the text actually is
            background_color=sg.Color.gold,    # Background-color
            text_color=sg.Color.navy,  # Text/font-color

            fonttype=sg.font_windows.Comic_Sans_MS, # Who doesn't like comic-sans?
            fontsize=14,    # Size of the text
        )
    ]
]
```

![image](https://github.com/user-attachments/assets/c0115002-7ef2-4924-a862-e43b121af5c2)

How to actually read what the user wrote in there will be explained later.

It is possible to make this element "readonly", doing exactly what you think it does.
The user will still be able to copy the text inside, but can't enter anything.
That's pretty useful if you just want to display values for the user.
You could use an `sg.Text`, but `sg.Input` looks better and is more convenient.

## Button

`sg.Button` creates a button the user can press to trigger certain things.
How to actually trigger something with a button will be explained later.

Many options for it are the same as for `sg.Text`, because buttons usually display a text:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.T("My button:")
    ],[
        sg.Button(
            "Push me!", # Button-text
            fonttype=sg.font_windows.Comic_Sans_MS, # I still like comic-sans
            fontsize=14,    # Bigger
            font_underline=True,    # Underline the text
            width=20,   # Width in characters
            height=5,   # Height in rows
            background_color=sg.Color.cadet_blue,   # Color of the button
            background_color_active=sg.Color.gold,  # While pressing the button, it turns "golden"
        )
    ],[
        sg.T("Amazing!")
    ]
]
```

![image](https://github.com/user-attachments/assets/58732fcd-c599-4f52-b51a-0241de4de4e2)

Buttons have a ton of additional options.
Like setting a bitmap (image) as the button-text:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.T("My button:")
    ],[
        sg.Button(
            bitmap="hourglass",
            text_color=sg.Color.red,
            width=25,
            height=25,
        )
    ],[
        sg.T("Amazing!")
    ]
]
```
![image](https://github.com/user-attachments/assets/5c7391b4-ecda-4c06-8395-81e8ea632d98)

It really pays off to read the documentation (once I am done writing it...).

Available bitmaps are proposed by the autocomplete-feature of your IDE (tested it in PyCharm), usually by pressing `Ctrl + Space`:

![image](https://github.com/user-attachments/assets/47ae5d30-299b-4abc-a6f0-95f6c345fb9e)


# Breaking out of the loop (events)

Remember this part of your template:
```py
### Main loop ###
for e,v in w:
    ...
```
As you might have noticed, the script will get stuck here.
The for-loop somehow won't be executed.

That's because you need to "throw" an event to go through the loop a single time.

There are 4 main ways to configure events:
- Using event-elements like `sg.Button`
- Enabling the default-events for interactive elements like `sg.Input`
- Binding custom events
- Throwing events manually from a different thread

All of these ways have something essential in common: **You have to set a key to throw an event to the loop!**\
If you do not set a key, the loop will pause until you close the window.

Whenever an event gets thrown, `e` will be set to the corresponding key (See the examples below).

## Using buttons, or default events
The first two ways are the easiest.
A button already comes with a builtin event.
Just set a key and you are good to go:
```py
import SwiftGUI as sg

### Global options ###


### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.Button(
            "Button 1",
            key="B1",
            fontsize=14,
        ),
        sg.Button(
            "Button 2",
            key="B2",
            fontsize=14,
        )
    ]
]

w = sg.Window(layout)

### Additional configurations/actions ###


### Main loop ###
for e,v in w:
    print("Event:",e)

    if e == "B1":
        print("Button 1 was pressed!")

    if e == "B2":
        print("Button 2 was pressed!")

### After window was closed ###
```
This structure is the basic idea behind swiftGUI (PySimpleGUI did it waaaaaay before I did...).
You now know how to differentiate between events and execute code accordingly.

To not slow down your code, Elements like `sg.Input` won't naturally throw an event.
You have to specifically ask for it:

Any element the user can interact with (`sg.Input`) has the parameter `default_event`.
Set this to `True` and an event will be thrown as soon as the user does something to the element.
What exactly the user has to do is dependent on the type of element, but obvious most of the times.
**Remember to set a key!**
```py
import SwiftGUI as sg

### Global options ###


### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            fontsize=20,
            default_event=True,
            key="Input"
        )
    ]
]

w = sg.Window(layout)

### Additional configurations/actions ###


### Main loop ###
for e,v in w:
    print("Event:",e)

    if e == "Input":
        print("The sg.Input was changed!")

### After window was closed ###
```

How to actually read what was written into the `sg.Input` will be explained later.

## Binding custom events
SwiftGUI is based on `tkinter`, a builtin package.
`tkinter` offers a lot of different events you can throw: [TKinter reference](https://anzeljg.github.io/rin2/book2/2405/docs/tkinter/event-types.html)
You don't need to know most of these, but it can be useful to know what's possible.

"Binding" events is done via the corresponding event-string, some of which are listed in the linked tkinter-reference.
To make your life easier, SwiftGUI offers the class `Event`, which contains the most common event-strings.

Bind an event by calling `.bind_event` on the elements instance.
To make your life even more easier, `.bind_event` returns the instance itself, so you can call it directly inside your layout:
```py
### Layout ###
layout:list[list[sg.BaseElement]] = [
    [
        sg.In(
            fontsize=20,
            default_event=True,
            key="Input"
        ).bind_event(sg.Event.ClickAny).bind_event(sg.Event.MouseEnter)
    ]
]
```
The `sg.Input`-element will not only throw an event once its text changed (`default_event = True`), but also when any mouse-button is clicked on it (`.bind_event(sg.Event.ClickAny)`), or the mouse simply enters the element (`.bind_event(sg.Event.MouseEnter)`).

Unfortunately, any of these events will throw the same key: `"Input"`.
To keep them apart, you can use the parameters `key_extention` and `key` of `bind_event`:
```py
yourElement.bind_event(sg.Event.ClickAny,key_extention="_Click").bind_event(sg.Event.MouseEnter,key="MouseEnter")
```
`key_extention` will be appended to the normal key, so the `ClickAny`-event will throw `Input_Click`.\
`key` replaces the key all together, so the `MouseEnter`-event will throw `MouseEnter`.

## Throwing events from different threads
Threading can be tricky for Python-beginners.
If you don't know how to use threading, skip this part.
If you do know threading, this part is very easy.

Just call `w.throw_event(key)` on a different thread.\
Done.

You can also pass a value (`w.throw_event(key,value)`), which will be added to the value-dict (explained later) under the given key.

# Reading and changing values
In swiftGUI, you can read and write values pretty easily.

Reading: `w[key].value`\
Writing: `w[key].value = new_value`, or `w[key].set_value(new_value)`

What exactly you are reading/writing depends on the type of element.
For `sg.Input`-Elements, `w[key].value` returns the text shown to the user as a string.

In my opinion, it's fairly obvious, what type the value has.
But I do try to add as many typehints as possible, to make it as easy as possible.

Note that for `w[key]` to work, the element needs a key.
If you don't specify a key, the element can't be accessed this way.

The sole purpose of `w[key]` is to return the element you put into the layout, so you could just save it in a variable before putting it in:
```py
### Layout ###
my_text = sg.T("Hello World")
layout:list[list[sg.BaseElement]] = [
    [
        my_text
    ]
]

w = sg.Window(layout)

### Additional configurations/actions ###
my_text.value = "Hello GitHub"
```

# Updating the layout
You can change most of the configuration of layout-elements after creating the window.
This way, you could e.g. make buttons change color, disable Input-elements, make text jump from one side to another, etc.

To update an element, get the reference (you could use `w[key]`) and call `.update` on it.
`.update` accepts most of the parameters the element itself accepts and if not, Python will tell you.
There are no annotations of `.update` atm, but I'm working on it...

Examples:

To update the background-color of some Element from a previous example:
```py
w["Input"].update(background_color = sg.Color.red)
```

To disable a button:
```py
w["ButtonKey"].update(disabled = True)
```
You get the idea...