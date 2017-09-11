Welcome to the Arcan Developer Exercises!

These are a series of exercises that intend to help you get perspective
as to what Arcan can be used for and how to interpret documentation
and debugging tools, how visualization problems can be broken down
and approached, and as a means of incrementally get an idea of how
the engine works internally.

The exercises have been grouped into three categories, based on their
perceived difficulty (i.e. beginner, intermediate, advanced), with
an additional 'low level' category for those that already are proficient
but want to build more advanced systems or interoperate with the
engine on lower levels.

Most exercises can be approached from two perspectives:

* 'Curious', developer that has a graphical application in mind.

* 'Engine Internals', developer that is interested in how the engine works.

For the curious developer, all you need is a working Arcan installation
and a text-editor. For engine internals, being comfortable with C and
associated developer tools is necessary. It might also be useful to have
access to a minimalistic tracer, e.g. [APITrace](https://github.com/apitrace).

Each exercise has a section that is marked based on the intended
perspective, and will hint at which calls are relevant, how to navigate
the documentation and code and the surrounding tools.

Note that the exercises marked _Low Level_ only target those interested
in engine internals and lower system level work (e.g. how to interact
with the engine by writing custom frameservers etc).

The sets are still woefully incomplete so a lot of pages are missing,
as they are written during short downtime periods. Check the tests/exercises
for cheating on solving the problems and for seeing how far the writing
has come.

## Beginner

The first exercise introduces you to loading and displaying images,
text and single- colored regions, along with first level debugging tools.

[Exercise 1: Hello Image](exercise_1)

The second exercise introduces you to transformation chains:
_scaling_, _rotation_, _blending_ and how they interact with _interpolation_.

[Exercise 2: Transforming](exercise_2)

The third exercise takes care of the necessary evil behind getting
access to input devices and the timing sources available.

[Exercise 3: Getting Control and keeping Time](exercise_3)

The fourth exercise works through how video objects can be connected
to each-other and which rules and caveats that apply.

[Exercise 4: Meet the Family](exercise_4)

This fifth exercise works though how a video object can be used as a
rotating storage that are cycled automatically, for applications e.g.
animation.

[Exercise 5: Framed](exercise_5)

The sixth exercise takes the first steps towards introducing _shaders_,
how the rendering rules for each video object can be defined
programmatically.

[Exercise 6: Shading](exercise_6)

The seventh exercise introduces other ways of sharing state and data
and builds on the 4th exercise, by adding _Null Surfaces_ and _Clones_.

[Exercise 7: Sharing is Caring](exercise_7)

The eight exercise goes through how to deal with the details of picking
objects, this is rather simple for the _curious developer_ perspective and
somewhat painful for the _engine internals_ one.

[Exercise 8: Who, What, Where and When](exercise_8)

The ninth exercise covers the rather limited set of audio playback features,
mainly sample playback and gain control. Later sessions will include source
recording and other forms of audio routing.

[Exercise 9: Bleeps and Bloops](exercise_9)

## Intermediate

Now the gloves are coming off as the basics are in place.
The first intermediate exercise is that of rendertargets, which cover a
key mechanism for off-screen rendering (sometimes called render to
texture) that are used for a number of effects and techniques.

[Exercise 1: Target for rendering](exercise_i_1)

The second exercise extends the topic on shaders by looking at some
engine built-in uniforms, how to define and set your own, and
performance considerations.

[Exercise 2: 50 Shaders of Grey](exercise_i_2)

The third exercise is the first of several that looks into the concept of
frameservers, with a longer description on how they are used and for
which purposes.

[Exercise 3: Serve me Up](exercise_i_3)

The fourth exercise concern texture coordinate management,
their defaults and what customized coordinate sets can be used for.

[Exercise 4: Slice of the Pie](exercise_i_4)

The fith exercise is about the context stack, and how it relates to
resource management.

[Exercise 5: Stacked, Know your Limits](exercise_i_5)

The sixth exercise looks into the, rather basic, set of engine
features that can be used for rendering 3D scenes.

[Exercise 6: The third Dimensions](exercise_i_6)

The seventh exercise returns to the frameserver concept and shows
how recordtargets are used for reading back.

[Exercise 7: A record for future generations](exercise_i_7)

The eight exercise looks into the more advanced debugging feature
where a special instance of Arcan is run in order to debug itself.

[Exercise 8: Monitoring for Change](exercise_i_8)

## Advanced
The first advanced exercise looks into how frameserver connections are
made, and the difference between authoritative and
non-authoritative connections.

[Exercise 1: Target Acquired](exercise_a_1)

The second exercise looks how an odd but potent combination of engine
features can be used to compare frameserver data against older iterations
of itself.

[Exercise 2: History Trail](exercise_a_2)

The third exercise expands again on the frameserver idea, and covers
how additional segments can be requested and (rejected or pushed) to an
existing frameserver, and what this is used for.

[Exercise 3: Multiple Segments](exercise_a_3)

The fourth exercise covers frameserver state-management, what events
to look out for and how state can be explicitly pushed between frameservers.

[Exercise 4: State of Mind](exercise_a_4)

The fifth exercise covers the special LWA (lightweight-) Arcan build
where Arcan can be used as an application engine and as a display server.

[Exercise 5: Arcan-in-Arcan](exercise_a_5)

The sixth exercise covers the networking modes when it comes to listening
for new connection, discovering new servers and so on (for protocol details,
see the corresponding Low-Level exercise).

[Exercise 6: Networking](Exercise_a_6)

## Low Level

The lower level exercises are more varied and slightly more verbose as they
also describe the surrounding reasoning, design decisions, ...

The first exercise walks through how namespace mapping works, which namespaces
that are available and how they relate.

 [Exercise 1: Deep in Namespace](exercise_ll_1)

The second exercise walks through how the engine is tested and where to add more tests.

 [Exercise 2: Testing Limits](exercise_ll_2)

The third exercise goes through how to use the shared memory API.

 [Exercise 3: Sharing Memories](exercise_ll_3)

The fourth exercise looks into the PoC hijack library.
 [Exercise 4: Meet Hi-Jack](exercise_ll_5)

The fifth exercise continues the practical networking example with a low-level
version that details communication protocol, state transfer and discovery.

 [Exercise 5: Networking](exercise_ll_6)

The sixth exercise looks into the security model along with support facilities for
fuzzing.

 [Exercise 6: Security](exercise_ll_4)
