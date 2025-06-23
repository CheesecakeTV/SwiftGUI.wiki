# Introduction

I try to keep it as easy as possible to create custom elements you can easily use in your layout.
It's easy, but not straight-forward. You won't know how to do it just by reading my code.
That's where this explanation comes in handy.

I differentiate between the following types of elements:
- `Widgets`, which just contain a single tk-widget (or ttk-widget) with nothing fancy going on
- `Custom widget`, which contain a single tk-widget, but do some crazy things automatically
- `Widget-container`, which contain and manage multiple elements

# Default options


# Widgets
The easiest case.
If you just want to wrap a widget, so it fits into sg-layouts, use the following template:
```py
class Example(BaseWidget):
    _tk_widget_class = tk.Text  # Class of your tk-widget
    defaults = DEFAULT_OPTIONS_CLASS      # Default options to be applied
```


