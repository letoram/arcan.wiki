Even if you admit it or not, debugging is a big part of a developers life and
actually getting to know the debugging facilities that are available may well
save a whole lot of valuable time.  For this purpose, we'll walk through some
of the debugging facilities hidden inside Arcan, first from a script developer
perspective and then from an engine developer perspective.

## Trace Sources
Lightly put, you are likely to approach debugging an issue either by checking
the current state of your data model for anomalies or by checking through
execution flow that manipulates said data model. Which one it is depends a
whole lot on the kind of bug you suspect that you are hunting. A lot of the
time, the issue that needs to be corrected is rather trivial (the engine is
really picky with arguments being passed and will happily terminate with an
error hinting which function, as soon as it encounters something unexpected).
In such cases, trace data might be all you need.

Start by making sure that you have a 'logs' subdirectory in your resourcepath.
By default (linux, bsd, osx) the engine will dump trace data to STDERR but on
windows, this data is sent to resourcepath/logs/arcan\_warning.txt and
arcan\_fatal.txt instead. Individual frameserver sessions (movie playback,
networking, ...) write text logs here in the format fsrv\_mode\_yymmdd\_hhmm.txt.
There might also appear files fitting the pattern of crash\_mmdd\_hhmmss.lua.
These are rather verbose dumps of a lot of engine states (see Crash Dump
Analysis below).

All video objects can also be tagged in order to ease tracing through logs and
dumps by calling ``image_tracetag(vid, tag)``.

You can also add to these logs by calling the ``warning`` function in a script.
For more detailed Lua- specific execution traces, you can use the following:

    system_load("scripts/calltrace.lua")();
    ...
    Trace(); -- close to suspected bug source
    ...
    Untrace(); -- after suspected bug source

This is excessively verbose, but will give you all function calls performed in
the Lua space.

## Debug Levels
You might have noticed that there is a mysterious command-line toggle '-g' that
you want to have at least one level active of for debugging. This flag
increases crash dump sizes, how much trace data that is exposed in logs etc.
The current level can also be accessed in the scripts themselves, through the
global variable DEBUGLEVEL.

## Monitor-mode / Crash Dump Analysis
For examining the current datamodel, you need a bit more advanced support. The
crash dumps can be loaded as any other lua script to write custom automated
analysis tools. One comes as a theme in the default distribution, called
`monitor_awb`. To load a log there, you simply use: `arcan monitor_awb
file:logs/mycrashdump.lua` and you get a UI that looks something like this.

For linux/bsd/osx, you can also hook this up as a monitoring mode `./arcan -M
10 -O monitor_awb mytheme` which will push a dump of the state to the
monitoring scripts every n logical ticks (above, n is 0). This allows the
script to monitor for specific changes over time.

You can also manually create crash-dumps without actually terminating the
engine by calling `system_snapshot(filename)`. Note that the resulting .lua
will be stored in the theme-specific subdirectory of your themepath and the
function refuses to overwrite any existing files.

## Frameserver- specific
It is a design goal that all external processes should expose at least a
primary representation (which is usually the game display, video playback or
similar) but also support secondary representations through the
`target_graphmode` function (for libretro, this function is a timing and cost
overlay, for networking, it means graphing traffic).

There is also the `target_verbose` that hints towards the number of calls
into the Lua space callback function for frameservers that support it (e.g.
frame-timing data in the decode frameserver).

### Developer Mode
With more advanced C skills, there's a whole lot more debugging that can be
done. In this section we'll go through how additional features can be enabled
and used.

#### Build System
There are a few build time options to make debugging the engine easier. These
can be activated with the `-DCMAKE_BUILD_TYPE=option` on the command-line to
cmake.

Possible values for _option_ are:
* Debug (disables optimizations, keeps frame-pointers and adds DWARF debug data to the binaries)
* DebugTrace (similar to debug, but key functions part of the video subsystem will also be written to stdout)
* Profile (prepare the resulting binary for use with gprof and similar analysis tools)

There is also another option that can be added through `-DENABLE_ASAN` which
activates the address sanitizer memory checker that's part of newer clang and
gcc builds.

_Debug_ and _DebugTrace_ also exposes another function to the Lua space,
`freeze_image`.  When used on a vid, freeze will call abort on the next call
that would modify the state of the specified vid.

#### Lua interface tracing
The implementation in each function that is mapped to the Lua space is prefixed
with a LUA\_TRACE(sym) macro, that by default does nothing. (It's defined in the
beginning of the file). By redefining it however, you get a quick way to
instrument all functions part of the C-LUA engine API. From the position where
the macro expands, the code convention dictates that you can access the
lua\_state through the _ctx_ symbol.

The following example would add the name of the function, the last known source
line and a timestamp to the output as a cheap way of figuring out how long time
the call took.


    #define LUA_TRACE(fsym) fprintf(stderr, "(%lld:%s)->%s\n", \
    arcan_timemillis(), lua_ctx_store.lastsrc, fsym);

#### Frameserver debugging
Multi-process debugging is a somewhat different beast than its single-process
sibling. It's not quite as bad as multithreading, but it's close. To make
things easier, you can set the environment variable
`ARCAN_FRAMESERVER_DEBUGSTALL=1`. Whenever a frameserver is launched, the
_pid_ of the process will be printed to stdout, and the frameserver will sleep
for 10 seconds. This is to give you enough time to attach a debugger to the new
pid without having to go through the hoops of first debugging the main arcan
process, then convince the debugger to jump to a new process (set
follow-fork-mode child) praying that the feature works.

On windows, the behavior is slightly different. Instead of sleeping
indefinitely it will spin checking a volatile variable. Find the frameserver in
question, attach to it with gdb and do:

    info threads
    thread 1
    set var a = 1
    break arcan_frameserver_libretro_run (or whatever)
    continue

to break out of the spinlock. Single stepping rather than jumping to an
explicit breakpoint seem to be very race condition prone.

