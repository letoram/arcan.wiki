This page act as a quick overview of the different parts of the API, and how
they are logically grouped together. For exploring and figuring out how/where
to use the different functions, look at the [Exercises](wiki/Exercises).

For documentation and actual reference as to behavior, arguments and examples,
see the .lua files in the doc/ subdirectory of the source repository.

## Setup
Creating and launching an appl is as simple as creating a folder with a name
that fits the pattern \[a-Z\]+\[a-Z0-9\_\] (e.g. _apitest_) with a corresponding
applname.lua (e.g. _apitest/apitest.lua_) script file. This file should define,
at the least, one function, again with the same name as the folder.

```lua
function apitest()
	warning("hello world");
end
```

To implement a handler for various events, simply create functions in the
global namespace that matches the pattern applname\_eventname, like this (will
be _very_ noisy):
```lua
function apitest()
	warning("apitest");
end

function apitest_adopt(source, kind, parent, last)
	warning("recover");
	return false;
end

function apitest_clock_pulse()
	warning("tick");
end

function apitest_input(iotbl)
	warning("input");
end

function apitest_preframe_pulse()
  warning("preframe")
end

function apitest_postframe_pulse()
	warning("postframe")
end

function apitest_display_state(disp)
	warning("display changed");
end
```

the _display state_ and the _adopt_ entry points are somewhat more complex and
used primarily for various corner cases (multiple screens, resolution switching
and switching appl while handing over external connections).

## Common Functions
The following section covers a brief overview and tabled grouping of most
functions exposed in the Lua API. In each group, the functions have been
ordered by estimated usefullness (from common / useful to special needs /
corner cases).

### Creation / Destruction
Most functions require an object identifier (vid- or visual-id) that either
come from this group of functions or belong to the reserved constants _BADID_ /
_WORLDID_.  The functions are sorted by their estimated usefulness (from common
to special cases)

| Name                    | Notes
| ----------------------- | ---------------------
| load\_image             | Synchronous (blocking)
| delete\_image           |
| load\_image\_asynch     | Provide callback to alert state
| render\_text            | Format string controlled
| null\_surface           | Never rendered but used as hierarchical anchors etc.
| fill\_surface           |
| color\_surface          | Will not have an image based backing store
| alloc\_surface          | Slightly faster than fill\_surface, for offscreen (below)
| launch\_target          | Requires a matching database entry (see db functions)
| target\_alloc           | Creates external listening endpoints, consumed on use
| launch\_avfeed          | Spawn frameserver with a specific archetype / packed arg
| launch\_decode          | Convenience version of launch\_avfeed
| raw\_surface            | Expensive
| random\_surface         | High- frequency, non cryptographic, pseudorandom 'noise'

All newly created objects start out invisible.

### Transformation
Transformations are packed into five groups: translation (move), rotation, scaling
(resize), blend and lifecycle. Except for lifecycle, these can be chained in a
_'first move to this position in n timesteps then to this other position while
rotating 45 degrees in m timesteps'_ fashion with controllable interpolation at
each step.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| blend\_image               | Special aliases in hide\_image, show\_image
| move\_image                | Absolute position
| nudge\_image               | Relative position
| rotate\_image              | Degrees, origo at center of object
| resize\_image              | Absolute values
| scale\_image               | Relative factor
| expire\_image              | Timed deletion
| center\_image              | Position relative to a source
| reset\_image\_transform    | Abort all pending
| crop\_image                | Crop by modifying texture coordinates
| instant\_image\_transform  | Perform all pending instantly
| tag\_image\_transform      | Attach callback trigger currently last group
| copy\_image\_transform     | Duplicate entire chain
| transfer\_image\_transform | Copy + Reset

### Relationships
Many video object properties are defined relative to a parent, and if none is
defined, WORLDID. With relationship- related functions, more complex hierarchies
can be established.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| image\_sharestorage        | Set two objects to share backing store
| link\_image                | Reparent an object to another.
| image\_inherit\_order      | Switch order- property to be relative or absolute
| image\_parent              | Get a visual-id to the current parent
| image\_children            | Enumerate children to a specific visual-id
| image\_mask\_set           | Control inheritance by masking a specific property
| image\_mask\_clear         | Deactivate a specific mask
| rendertarget\_attach, detach | change the attachment related to a rendertarget
| image\_mask\_toggle        | Flip a specific mask
| image\_mask\_clearall      | Deactivate all masks

### Draw Tuning
More advanced image operations for special effects, calculations and state management.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| order\_image               | Change draw order
| image\_clip\_on / \_off    | Toggle clipped drawing against parent
| image\_texfilter           | Change scaling filtering options (none,linear,..)
| image\_set\_txcos          | Change 4 s,t texture coordinates used for drawing
| image\_set\_txcos\_default | Reset texture coordinates to default or mirrored
| image\_scale\_txcos        | Change 4 s,t texture coordinates with a factor
| force\_image\_blend        | Specify blend-mode rather than letting engine decide
| image\_access\_storage     | Callback-access individual pixels
| image\_resize\_storage     | Change dimensions of the underlying backing store
| image\_origo\_offset       | Change origo used for applying rotate transform
| persist\_image             | Flag a visual-id to survive context push/pop
| image\_framecyclemode      | Rotate backing store per frame for frameservers
| resample\_image            | Use a shader to create an up/downscaled version
| image\_pushasynch          | Make an asynch image load synchronous
| image\_tesselation         | Subdivide the normal quad into a denser mesh

### Animation
Animation in its more primitive forms is simply having a set of state images where
the currently displayed one is changed at a set rate.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| image\_framesetsize        | Allocate secondary frameslots
| image\_transform\_cycle    | Set an automatic tick/cycle rate
| image\_active\_frame       | Change the displayed frame for a visual-id
| set\_image\_as\_frame      | Assign source to a frameset slot in a dest

### Shaders
Most graphics platforms provide some kind of accelerated drawing / effect routines,
which one that is in effect can be seen with the constant SHADER\_LANGUAGE (
something like GLSL120).

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| build\_shader              | compile a GPU specific program, 'shader'
| shader\_uniform            | set / update variable in a shader
| image\_shader              | associate a shader with a video object
| shader\_ugroup             | derive a net set of uniforms from a shader

### Offscreen
Advanced graphics effects, sharing or GPU assisted computing use off-screen
accelerated drawing to a memory buffer that is not mapped to any display.
These are treated as secondary drawing pipelines to which existing objects can
be reassigned.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| define\_rendertarget       | offscreen rendertarget to vid- storage
| define\_recordtarget       | rendertarget + encode frameserver feed
| define\_calctarget         | rendertarget + readback + callback function
| define\_linktarget         | rendertarget reusing pipeline
| define\_feedtarget         | direct associate with output
| define\_nulltarget         | bufferless output target
| define\_arcantarget        | create upstream secondary surface
| rendertarget\_forceupdate  | immediately process the drawing pipleine of a RT
| rendertarget\_vids         | retrieve the current pipeline
| rendertarget\_detach/attach| modify the pipeline
| rendertarget\_reconfigure  | modify output properties
| define\_linktarget         | rendertarget with a pipeline derived from another
| rendertarget\_forceupdate  | immediately process the drawing pipeline of a RT
| recordtarget\_gain         | change audio mixing for a source in a recordtarget
| rendertarget\_noclear      | save memory bandwidth when a full- clear is not needed
| rendertarget\_reconfigure  | reconfigure densities, force reraster of vector assets
| rendertarget\_vids         | enumerate vids associated with a rendertarget pipeline
| rendertarget\_id           | tag the rendertarget with a uniform accessible id

### Global Graphics State

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| max\_current\_image\_order | Return the highest used order value
| image\_screen\_coordinates | Apply transforms and get coordinates in screen space
| switch\_default\_scalemode | Change the default scale operation (deprec.)
| switch\_default\_texmode   | Change the default texturing mode
| switch\_default\_imageproc | Change the default image upload processing mode
| switch\_default\_texfilter | Change the default scaling filtering mode
| resize\_video\_canvas      | (Displayctrl), change output render resolution
| video\_displaymodes        | (Displayctrl), change device resolution
| map\_video\_display        | (Displayctrl), change device output source
| video\_3dorder             | Process 3D pipeline before or after 2D one
| video\_synchronization     | (Displayctrl), change synchronization strategy
| push\_video\_context       | Save and free current render pipeline
| pop\_video\_context        | Free current pipeline and restore old
| storepush\_video\_context  | New context gets a vid with a RTT of the previous one
| storepop\_video\_context   | Restored context gets vid with RTT of the previous one
| system\_defaultfont        | Define the font that \\f,0 would resolve to
| set\_context\_attachment   | Change which rendertarget new objects are attached to
| video\_displaygamma        | Access, share or modify display color lookup tables

### Properties
Routines for querying / resolving object state. Many of these functions take a time
argument in order to resolve future states according to current transformation chains.

| Name                                 | Notes
| ------------------------------------ | -------------------------------------
| valid\_vid                           | Check if visual-id maps to a valid object
| image\_surface\_resolve\_properties  | Apply transforms and get state
| image\_surface\_properties           | Return local (non-transformed) state
| image\_storage\_properties           | Apply backing store information
| image\_storage\_slice                | Create a sliced store for cubemaps and 3dtextures
| image\_hit                           | Used for collision detection
| pick\_items                          | Used for collision selection
| image\_surface\_initial\_properties  | For restoring initial state
| text\_dimensions                     | For UI component layout without rendering
| image\_matchstorage                  | Check if two sources has the same backing store
| image\_get\_txcos                    |
| image\_state                         | Check if rendertarget,3dobj,frameserver,...
| image\_loaded                        | Check asynch- load state
| current\_context\_usage              | Chck amount of allocated vids vs allowed
| image\_color                         | Change the color of a color\_surface
| image\_mipmap                        | Change the mipmapping settings

### Database
Primarily for launching external targets or for keeping user/appl/session specific
configuration.

| Name                    | Notes
| ----------------------- | --------------------------------------------------
| store\_key              | save one or multiple kv- pairs to target,config or appl
| get\_key                | retrieve a specific kv from a specific domain
| match\_keys             | search for matching kv pairs
| list\_targets           | list valid targets for launch\_target
| list\_target\_tags      | get sorting/categorisation tags for target
| target\_configurations  | list valid configurations for launch\_target

### Audio
Audio support is still primitive, mostly used for gain control and recording for
define\_recordtarget. Will change in 0.6-0.7 releases.

| Name                | Notes
| ------------------- | ------------------------------------------------------
| load\_asample       | Preload a sample and map as an audio source
| play\_audio         | Play a preloaded sample
| delete\_audio       | Delete a preloaded sample
| audio\_gain         | Set playback gain (with possible fade) for an audio source
| capture\_audio      | Activate audio capture / playback from a valid input
| list\_audio\_inputs | Enumerate currently available inputs

### 3D
3D support is rather primitive, intended most for rendering simple models.

| Name               | Notes
| ------------------ | -------------------------------------------------------
| new\_3dmodel       | Create an empty 3d model contain
| finalize\_3dmodel  | Apply static transformations and generate bounding data
| add\_3dmesh        | Attach a mesh to a 3d model
| attrtag\_model     | Change model drawing flags
| mesh\_shader       | Change shader used for model or for individual mesh
| move3d\_model      | 3D transforms behave similarly to their 2D counter-parts,
| rotate3d\_model    | except they take additional arguments for Z value and
| orient3d\_model    | nudge being replaced with forward/strafe based on view
| scale3d\_model     | and up vectors.
| forward3d\_model   | Move along the view vector
| strafe3d\_model    | Move relative to the cross between the view and up vector
[ step3d\_model      | Combine forward and strafe motion
| camtag\_model      | Convert a 3d model into a camera
| build\_3dplane     | Generate basic meshes
| build\_3dbox       | Generate a cube or rectangular box
| build\_cylinder    | Generate a cylinder model wit or without endcats
| build\_sphere      | Generate a sphere or a hemisphere
| build\_pointcloud  | Generate a model based on a number of points
| scale\_3dvertices  | apply a destructive transform to all vertices
| swizzle\_model     | Flip primitive vertice winding direction

### System and Device Control
This class of functions is especially relevant to track or monitor, filtering them
out removes most options for dynamic code execution.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| shutdown                   | Asynch, won't occur immediately
| system\_load               | Loads .lua, .so/.dll, ...
| system\_context\_size      | Change number of allowed visual-ids in new contexts
| system\_collapse           | Used for switching appl or merging context stack

### File / Resource IO
These should be used sparringly, most configuration related data should be managed
through the database functions.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| resource                   | Test if string resolves
| glob\_resource             | Scan for a resources matching pattern
| zap\_resource              | Delete resource
| open\_nonblock             | Create context table for asynch-I/O
| save\_screenshot           | Store vid or display contents to file
| open\_rawresource          | Global state for pushing short strings to one
| close\_rawresource         | synchronous output file. Should be avoided if
| write\_rawresource         | at all possible.
| read\_rawresource          |

### Accelerated Cursor
On some limited pointers, there might be faster ways of drawing a mouse cursor
than manually mapping it to a vid.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| cursor\_setstorage         | Assign a vid backing store to the cursor plane
| cursor\_position           | Query the current cursor position
| move\_cursor               | Reposition the cursor to an absolute X,Y coordinate
| nudge\_cursor              | Move the cursor relative to its current position
| resize\_cursor             | Change the cursor output dimensions

### Input
Most input management is through the applname\_input\_event which includes
tracking new devices and so on. Scanning mechanism for detecting hotplug etc.
is managed in the platform layer, transparent to the appl.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| kbd\_repeat                | Change desired press- repeat rate for translated devs.
| toggle\_mouse\_grab        | NOP on some video platforms, cursor device control
| inputanalog\_filter        | Change filter core size and analog filter method
| inputanalog\_query         | Query for available analog devices
| inputanalog\_toggle        | Toggle an analog device on or off
| utf8kind                   | Quick and dirty helper for UTF8- testing
| decode\_modifiers          |

### Special Devices
The led interface is rough and immature, backend is intended to be rewritten as
it currently support a very limited set of device types. Will be used for both
keyboards, custom mood-leds and display backlight.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| set\_led                   | Toggle a single led on / off
| led\_intensity             | Set the brightness level for a single led
| set\_led\_rgb              | Request a specific color for a single led
| controller\_leds           | Get the number of availabe leds on a controller
| vr\_setup                  | Activate a VR controller session (if available)
| vr\_metadata               | Retrieve display metadata from the VR controller
| vr\_map\_limb              | Associate a VR- related input device with a model

### Networking
Networking inteface design is mostly finished, frameserver backend still has some
work planned making this set of functions experimental until after 0.6. We are also
missing a secure keystore with keyword aliasing.

| Name                       | Notes
| -------------------------- | -----------------------------------------------
| net\_open                  | Connect to a server
| net\_push                  | Send a message, serialize a vid backing store, ...
| net\_accept                | Accept an incoming connection
| net\_listen                | Listen for incoming connections
| net\_push\_srv             | Push to one or multiple connected clients
| net\_disconnect            | Force disconnect a connected client
| net\_discover              | Query local network or index catalog for servers
| net\_authenticate          | Send authentication primitives
| net\_accept                | Accept authentication or push request

### Target Control
Used for external process launch and control. Functions marked (E) will queue an
event to the in- queue of a connected target or frameserver. Functions marked (D)
will push a descriptor or similar handle depending on OS. There is also a rich
number of events that are delivered to the associated callback, check shmif event
header for details.

| Name                          | Notes
| ----------------------------- | -----------------------------------------------
| launch\_target                | Needs an ID from the database functions
| target\_alloc                 | (ED) Push a subsegment or listen for connection
| target\_input / input\_target | (E) Input table must match format of \_input\_event
| suspend / resume \_target     | (E) state control, pause processing / polling
| message\_target               | (E) custom short utf-8 message
| accept\_target                | Accept a request for a new subsegment
| pacify\_target                | Disconnect / Destroy frameserver but keep data.
| stepframe\_target             | (E) for synchronous transfer clocks
| snapshot\_target              | (E/D) For targets that reported a snapshot size
| restore\_target               | (E/D) For targets that support snapshots
| bond\_target                  | (E/D) Both targets need snapshot and same format
| reset\_target                 | (E) hint only
| target\_displayhint           | (E) hint on desired resolution
| target\_fonthint              | (E/D) send font information
| target\_devicehint            | (ED) switch accelerated graphics device or connection path
| target\_updatehandler         | Replace active callback- function
| target\_framemode             | (E) Hint on frame-delivery (synch, skipping)
| target\_verbose               | Emit more / detailed events with frame delivery
| target\_seek                  | (E) Forward / Rewind to point in time (if supported)
| target\_flags                 | Specialized tuning for engine management
| target\_synchronous           | Block/ack each transfer (expensive)
| target\_parent                | Get primary segment for subsegment visual-id
| target\_metadata              | Retrieve a table with tracking data
| target\_coreopt               | (E) Send K/V pair
| target\_graphmode             | (E) Deprecated, for changing render modes

### Debugging
Support functions for getting performance or state data that might assist when
troubleshooting some issue.

| Name                 | Notes
| -------------------- | -----------------------------------------------------
| image\_tracetag      | Attach a string to vid
| warning              | Output a colored warning string to terminal
| system\_snapshot     | Store .lua parsable state dump
| system\_identstr     | String that identifies underlying arcan build
| benchmark\_enable    | Toggle data collection
| benchmark\_timestamp | Get system timestamp
| benchmark\_data      | Grab/Flush collected data
| freeze\_image        | Debug build only, abort() on vid- modification

### Support Scripts
The default distribution has a series of support scripts that are stored in the
system script path (typically shared/arcan/scripts), reserving the 'builtin'
folder for accessing these.

         benchmark.lua - used for tests/benchmark
         mouse.lua - mouse gesturing
         keyboard.lua - translation table for keysyms to characters / labels
         composition_surface.lua - crude window manager
         hook/input_playback, input_record - used for testing and demonstration
