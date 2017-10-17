This page outlines the strategy for achieving support for external window
management, drawing API and network transparency. These features are the
primary focus targets for the 0.6.x set of releases, in order to be able to
absorb experiences from working with the more advanced low-level rendering
features in 0.5.x.

Starting with _external window managers_: one reason for the specific style of
Lua use that is present in the C-Lua bindings in the engine is that the
scripting layer should be able to be elevated into an external privileged
protocol by redefining the normal stack manipulation functions as they already
form the encode/decode stage of a protocol. Since the rate of which functions
change in the scripting API has slowed down considerable, and that the current
set of applications (durden etc.) demonstrate that the current API features
match and surpass what current X11 desktops/WMs have been able to achieve using
Xlib/XCB -- all that is left is to recompile the API binding module and tie it
to IPC primitives. Then, the model of external window managers in X11 is
fulfilled, but using a different protocol than normal clients, thereby avoiding
many of the inherent synchronisation problems that plague X11. This can be
mixed and matched with the Lua layer that is normally in place; some of the
existing processing, filtering etc. scripts can be reused by an external window
manager, principally working as a configuration 'API' - though the control
hand-over details need to be considered carefully.

Unfortunately, there are still some deficiencies in the API documentation
currently that prevents the 'inargs/outargs' fields to act as a
template/interface-description language for generating the window-manager
protocol bindings, but that means there's further reason to revise the
documentation and the format so that it can be used and verified to serve as
both interface and documentation. When that is in place, generating bindings
and implementing a simple WM or two should be trivial. The more interesting
prospect is to generate bindings that can translate from the WM- related subset
of the X11 protocol, possibly allowing existing X11 WMs to be reused.

_A drawing API_ is necessary in order to cut down on the memory bandwidth
issues that will become increasingly apparent as display resolution and
framerates keep increasing. Allowing clients to only pass handles that
represent GPU resources work up to a point, but brings the severe issue that
accelerated GPU access is a privilege boundary and a dangerous one at that - it
is a tough challenge to get GPUs to work according to agreed upon
specifications, it is tougher still to get them to perform under such
conditions, particularly when resources are becoming saturated. Doing so in a
way that is secure under such conditions are harder still. It is currently
not very difficult to create GPU accelerated clients that trigger priority
inversion or outright crashes the display server, which, if DoS is in your
threat model, is a security failure.

As more and more producers working with vector- defined contents, pushing
rasterisation further down into the display chain becomes more beneficial.
What's now old will become new again. This is more in the sketch state as it
ties into the progression of VR support for managing clients that expose a
volumetric state representation, and will likely bias towards tessellated
meshes rather than say, bezier patches or NURBS. The scaffolding is in place in
terms of negotiating the VOBJ- substructure as a carrier of mesh- and metadata,
reusing the normal buffer slots for texture packing.

Incidentally, the answer to the drawing problem is the same as for the external
window manager. The scripting API encompass most, likely all, requirements for
GPU- friendly draw-call proxying, without introducing additional parsers or
increasing attack surface in other ways. The rendering itself can also be
proxied by using a lesser privileged arcan\_lwa instance as an interpreter,
protecting the main display server instance against malicious workloads.

For _networking_, things become more interesting. Most features are in place for
building a shmif-server library (and starting with 0.5.3, a basic such library
exists) that reuses most of the code that is present for managing frameservers
in the normal arcan build. This will be used to allow TUI clients to multiplex
other clients unto its own surface. As part of shmif, it is possible to indicate
that a client should MIGRATE (as default or fallback on connection termination)
to another path or set of primitives.

This allows the server to hand over connection primitives to a proxy, that can
be bridge over a network. The type-model of segments and subsegments
will then serve as means for selecting the best compression algorithm and
settings for the job. This is, on paper at least, where the "lightweight-Arcan"
build combines with both the drawing format and the external window manager
protocol to get transparency with a construction of (local-lwa) <->
(shmif-proxy(client)) <-> (shmif-proxy(server)) <-> (remote-lwa) <-> (remote
arcan) setup. Given the complexity of the task, it is hard to know how well
this plays out in high latency high packet loss situations - but there's only
one way to find out for sure.
