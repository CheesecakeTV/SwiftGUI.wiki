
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

