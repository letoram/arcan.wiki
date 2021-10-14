# Exercise 1

Welcome to the first exercise set. Here, we will look at how to get access to basic
image objects and get an idea of how to use them. Note that this is not written
as a finished _step-by-step_ tutorial but rather something slightly more
cryptic that provides you with hints and links towards where to look but you
are expected to 'solve' the issues yourself.

If you get stuck, solutions will be available in tests/exercises in the source
repository. It is assumed that you have an installation that is up and running
and some very basic (functions, tables, iterators, conditionals) view of
programming in Lua. For a quick syntax rundown of the basics that may be useful
here:

```Lua
function myfun(arg1, ...)
 local ul = 10
 local tbl = {1, 2, 4, 8, 16, 32}

 print(#tbl);
 tbl["can also be non-indexed"] = true
 print(#tbl, "though these are counted differently")

 local sub = function(a, b)
	ul = ul - 1
  return a + b + ul, a - b
 end

-- index starts at 1, default step is +1, evaluation is <=
 for i=1,#tbl-1 do
  print(sub(tbl[i], tbl[i+1], type(tbl[i]))
 end

 for k,v in pairs(tbl) do
  print(k, v)
 end

 for i,v in ipairs(tbl) do
  print(i, v)
 end

 local me
 me = function(i)
  return "hi: " .. tostring(i)
 end

 print(me(12))

-- ul = ul < 0 ? 0 : ul;
 ul = ul < 0 and 0 or ul
end
```

 Each subtask builds upon the previous one, so use / modify the same source
code files to speed things up.

The subtasks to go through here are as follows:

## 1 - Hello Single Color

Create a Program that displays a full-screen, single color surface, call it
exercise1.

_Hint 1:_ Arcan enforces a naming convention, the main folder should have the
same name as the desired application name, and there should be at least one
file with the same name as the folder (+ the extension .lua). That file should
have at least one function (the entrypoint), again named the same as the
application name.

_Hint 2:_ All built-in functions have a corresponding .lua file in the doc/
subdirectory, where you can find arguments, description and example of use.
There is also a script (mangen) that can generate man-pages from these scripts.

_Hint 3:_ Look for a function called color_surface, note that newly created
surfaces start out hidden (use show_image, blend_image), also check the
contents of the globals VRESW and VRESH.

## 2. Loading and Displaying an image

Load and show an image specified on the command-line, with error handling.

_Hint 1:_ An indexed table of command-line arguments are passed to the
entry-point function as the first argument.

_Hint 2:_ Use _warning()_ and _return shutdown()_ to convery error messages /
terminate.

_Hint 3:_ Resource loading is hierarchical, use _resource()_ function to query
the availability of a specific resource.

## 3. Going Asynchronous

By default, image loading is a synchronous operation. That means that the
engine will block and stall until the image has loaded. This is undesirable in
more advanced applications. Replace the image-loading from the previous step
with the _load_image_asynch_ version.

_Hint 1:_ Look at the example in the documentation for how to use the callback
property.

## 4. Dumping and inspecting State.

After loading and showing the image, use the system_snapshot() function to
generate a dump of your current objects and their internal state. Save one and
look at the contents. Make sure that it survives multiple invocations of the
same program.

_Hint 1:_ You may need to call zap_resource() if your state-file already
exists.

## 5. Loading a font and rendering text.

The output should say 'Hello World' with a different color and size for each
character and it should be drawn at the center of the screen.

_Hint 1:_ Look into the _render_text_ call for format string options.

_Hint 2:_ The text renderer is _stateful_, the last loaded font and size will
remain active until overridden.

_Hint 3:_ fonts/default.ttf is usually available.

_Hint 4:_ To position the image (_move_image_) you may need to know its
dimensions (_image_surface_properties_).

Take a look at the difference between drawing the text at an absolute grid
position, and at an offset (+0.3).

## 6. Handle Window Resizing

A quirk that one have to deal with is that arcan can be run in several
different contexts: as a display server/windowing system, as a client within an
existing window system and as a client to itself.

The last case has a whole lot of nuances to it that will be saved for much
later, but the one thing to handle already is that of the window resizing. Not
all windowing systems permit graphical clients like this one to just resize,
and there might be a conflict resolution needed between the display size that
the windowing system wants you to use, the size that you can provide, and the
size that is ideal for your contents.

This exercise requires that you run as a client in some other windowing system,
X11, Quartz, Wayland and so on. In turn, this requires that arcan is built with
a suitable platform, typically sdl2.

Start by implementing an event handler for _display_state_ and print the VRESW
and VRESH globals. Resize the window and notice how it changes.
