
# Getting started

This tutorial will help you creating great, complicated interfaces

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



