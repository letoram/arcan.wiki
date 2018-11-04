# Exercise 3

The third exercise set looks into device input events,
timed events and some of the support scripts that can help.

The subtasks to go through here are as follows:

## 1 - Event Handler

Create a function that receives input events and dump
the fields of an input event to the standard output.

_Hint 1:_ The engine will look for a function called applname_input

_Hint 2:_ The argument to the input event function is a key- indexed table.

## 2 - Clock Ticking

Create a function that spawns a randomly colored rectangle at random
positions of the screen every second clock pulse.

_Hint 1:_ Similar to input events, but the suffix is clock_pulse.

_Hint 2:_ Lua built-in function math.random is available.

_Hint 3:_ Look into _expire_image_ and _delete_image_ to prevent the
periodic creation from eventually running out of resources and terminating.

## 3 - Translating Keyboard

There are many somewhat complex problems when it comes to internationalization
and input, even for as something as seemingly trivial as getting textual
representation of which keypress should translate to what and when.

The naive and overly simple approach to that particular problem is the
purpose of this exercise. Find a way to translate the input event handler
events for keyboard devices, and print a higher-level representation of
a keyboard button event when a button is released. A sample table
that can be used can be found in builtin/keyboard.lua.

_Hint 1:_ Look into _system_load_.

_Hint 2:_ The keysym field in the input table fits as an index into the table
returned from running the keyboard script.

Find keys on your keyboard are problematic, and try to answer why
those particular keys are mistranslated. The first exercise in this
set may help you.

## 4 - Simple Cursor

There are two approaches to handling a mouse cursor. One is to simply have
an image that is moved around whenever a corresponding input event is received.
This has the problem of forcing a lot of unnecessary redraws (wastes energy) and
of making sure to keep the cursor image drawn last.

There is also an accelerated rendering path for a cursor, but the image that is
used has some restrictions (these are covered later when it comes to sharing
storage between video objects).

Create a cursor that can be moved around the screen using the arrow keys
and a mouse input device.

_Hint 1:_ Use _cursor_setstorage_, _resize_cursor_ and _move_cursor_.

## 5 - Mouse Gestures

There is a more complex mouse support script hiding in
resources/scripts/mouse.lua that can be used to get access to events such as
over/out/hover/click/doubleclick etc.

Use this support script to implement dragging a square when holding
the left mouse button.

This is a rather complex script to use, do not spend too much time on this.
Other exercises are more important and the boiler-plate code in the script
can be grabbed from some of the code examples in the source tree.

_Hint 1:_ Gestures need access to a timer, connect mouse_tick in your clock_pulse.

_Hint 2:_ _mouse_input(x, y, button_table)_ where button_table is an indexed table
of boolean values representing each button state (left, middle, right, ...).

_Hint 3:_ _mouse_setup_native(vid)_ uses the accelerated path, _mouse_setup(vid,
layer, depth, cached, hidden, opttbl)_ uses the manual method.

_Hint 4:_ _mouse_addlistener(handler, events)_ handler table should have a field
for _own_ (callback(vid) return true if the handler takes care of the vid), for
_name_ and one function entry for each event ('click', 'over', 'out', 'drag',
'press', 'release', 'drop', 'hover', 'motion', 'dblclick', 'rclick').

## Internals Level

(Internals will be fleshed out when all normal exercises are ready)
