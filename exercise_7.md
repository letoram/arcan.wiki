# Exercise 7

Time for a gentle introduction to the most complex part of Arcan -
Frameservers.  For this set, you will want a second terminal from which to try
things. You also need to verify that your build of arcan includes a binary
called afsrv\_decode.

## 1 - Testing the waters

From a terminal of your choice, run:

    afsrv_decode

With the environment variable ARCAN\_ARG set to help. In bash, this would be
something like:

    ARCAN_ARG=help afsrv_decode

This is not a user facing binary in itself, we will work with it using only Lua
functions for now, but pay attention to the part of the output that says
'accepted media arguments'.

afsrv\_decode consolidates media 'source' access. The ones it has access to
depends on your installation and can range from video files and networked video
streams to webcam devices.

Create an arcan appl with a media file inside of it. Use ref:_launch_avfeed_ to
launch a frameserver in 'decode' mode and provide the media file as argument.

## 2 - What goes on

Dump the members of the cb(source, status) handler functions during playback.
Start arcan with the environment ARCAN\_LOGPATH set to somewhere, e.g. /tmp.

Re-run your script from #1, look at the logfile being created. Use _target_verbose_
on the vid to enable more verbose output, compare running with verbose mode
enabled versus not.

## 3 - Starting and stopping a lot

Continue with the example from #1 and start it in a suspended playback state.
See _suspend_target_ and _resume_target_ for controls. Add an input handler so
that when you press a button, it advances one frame. See _stepframe_target_ for
how to achieve that.

Use _target_seek_ to move playback to the middle of the clip before resuming
playback.

## 4 - In the event of failure

Add a transform cycle that moves the playback vid around the screen endlessly.
Implement it so that when the playback terminates, the same video file
relaunches and the object resumes its position and transform from where the
previous one stopped.

Hint: _copy_image_transform_ might be useful.

## 5 - Sharing Again

Create a visible null surface and share the storage from your decode playback.
Add a clock pulse handler, and after a few seconds destroy the source vid and
note what happens.
