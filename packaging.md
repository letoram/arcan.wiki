Arcan is difficult to package and integrate into a distribution, although
it is likely not as painful as Xorg - we're talking about working against
20+ years of system-integration legacy, and there's a lot of options
to try and account for many interests. Depending on which scripts you run it
with, you can use it as graphical boot UI, virtual-terminal replacement,
installation UI, full desktop, display-manager and anything in between.

A goal is to to be configurable to the point that distributions _should_ be
able to pick a fitting combination for their user-space management model,
but steer away from setting direct policies towards as to how that is to be done.
Therefore, very few assumptions are made in regards to available file-systems
and hotplug- management and will remain adamant towards suggestions of "integrating" parasitic
dependencies such as DBus, Udev, Systemd or other projects that would tie the
codebase to depend on service/event management,  /dev, /proc or /sys layout as
it is a goal to be able to get accelerated low-mid level graphics working statically,
even in a read-only environment with a minimal init. Patched builds that ignore this
should at least have the decency to clearly mark that in the DISTR_TAG so that
bug reports can be treated accordingly.

The biggest complication come from the video/audio/input platform and from the
special "lwa" build. System graphics on this level are quite hard to work with and to
debug. Therefore, the choice has been to statically link/tie these layers together
and tag the build accordingly. The primary development platform is egl-dri, while
the sdl one is mostly provided for testing/trying things out without being forced
to run on a dedicated low-level graphics setup.

The audio platform is a bit special in its dependence on openal for the main build,
and a patched version of openal for the LWA build. This is a sub-optimal solution
that will be changed, but it will take some time. That is why the build system looks
for external/git/openal, and the external/git/clone.sh script clones external gits
for this purpose.

### Suggestions

* Possibly have two different package options that are mutually exclusive
based on platform, like arcan-sdl or arcan-dri. Alternatively provide both
binaries and let the user decide. There is a problem with the libarcan\_shmif\_ext
library in that case, since it depends on the corresponding video platform
of the arcan build.
 
* Provide some kind of launcher script to set up mapping to local rules and
policies by setting environment variables, selecting main binary and
frameserver prefix, log and similar sensitive storage. For desktop use,
a fallback appl and a relaunch-on-crash (most clients can reconnect) is
also advisable.

Depending on how fine-grained your package management scheme is (everything
from separated -dev headers and onwards), you likely want to split things
up into different packages. The following table tracks all related project
binaries and tools:

| binary             |    role      | required  | notes                                                  |
| ------------------ | ------------ | --------- | ------------------------------------------------------ |
| arcan              | main         | yes       | (see video- platform suggestion)                       |
| arcan\_db          | cfg- tool    | yes       |                                                        |
| arcan\_frameserver | chainloader  | yes       | cleans environment, sets up sandboxing etc.            |
| afsrv\_terminal    | CLI-shell    | no (rec.) | provides a command-line shell and terminal emulator    |
| afsrv\_decode      | media-decode | no (rec.) | provides video/media/data decoding                     |
| afsrv\_encode      | media-encode | no (rec.) | provides media encoding, optionally OCR, vnc server    |
| afsrv\_net         | networking   | no (ign.) | networking code test-bed, ignore for now               |
| afsrv\_remoting    | remote-cl    | no (rec.) | provides VNC client support                            |
| afsrv\_avfeed      | media-integ. | no (ign.) | only for special projects, ignore                      |
| afsrv\_game        | game         | no (rec.) | provides support for running libretro- cores (gaming)  |
| arcan\_lwa         | nested run   | no (rec.) | see arcan\_lwa section                                 |
| libarcan_shmif     | main-dev-lib | no (rec.) | required for building/running support tools right now  |
| libarcan_shmif_ext | 3d-dev-lib   | no (rec.) | accel-graphics support, tied to arcan video platform   |
| libarcan_shmif_tui | text-dev-lib | no        | used for building text- UIs, will get a supported lua- |
|                    |              |           | based runner/bindings soon                             |
| libahijack_sdl12   | preload-lib  | no (adv.) | req: sdl1.2-dev, arcan build with -DDISABLE_HIJACK=ON  |
| aclip              | tool         | no        | req: arcan_shmif                                       |
| aloadimage         | tool         | no        | req: arcan_shmif, separate build: src/tools/aloadimage |
| arcan-wayland      | tool         | no        | separate build: src/tools/waybridge                    |
| xarcan             | tool         | no        | separate git (github.com/letoram/xarcan.git)           |
| vrbridge           | tool         | ign       | separate build: src/tools/vrbridge                     |

adv = advanced, rec = recommended, req = requires, ign = ignore

The SDL2 and Qemu bindings have also been ignored here. Then there is the choice of providing the manpages
for the scripting API or not. They are by default not installed as they pollute the manpage namespace
rather heavily. They can either be provided in their normal .lua form (doc/\*.lua) or as generated
manpages via cd doc; ruby docgen.rb mangen

## Example Configuration

An easy setup / layout is to have a folder structure like:

        /home/user/
                  .arcan/
                         arcan_db.sqlite (will be automatically created)
                         resources (symlink /home/user or some subdir like /home/user/Documents)
                         appl (copy of the /usr/share/arcan/appl folder so that it is modifiable by the user)

And then install other appls like durden or prio into /home/user/.arcan/appl. With access to audio/video/input,
most things should be auto-detected. This can be further fine-grained or tuned later with all the different
ARCAN\_XXXXPATH environment variables.

### Relevant Build Options

-DDISTR_TAG=string ; use this tag to help identify your build, the engine will
tag video/agp/audio/input platform along with git revision and use this tag in
crash dumps.

### Distribution Notes

This is just some test- steps that have been reported to lead to successful
local from-source builds in various distributions:

*Voidlinux*

    (for main project)
    xbps-install -Su
    xbps-install git cmake libdrm libgbm libGL libEGL make gcc libdrm-devel MesaLib-devel

    >important< mesa-intel-dri etc. depending on hardware.

    (for frameserver support, role = base : build) 
        decode =  libvlc : libvlc-devel
        encode =  libavcodec, libavdevice, libavfilter, libavformat,
                  libavresample, libavutil, libpostproc, libswresample,
                  libswscale, liblzma, bzip2 : ffmpeg-devel bzip2-devel liblzma-devel
        remoting = libvncserver : libvncserver-devel

        user/service needs access to:
            input, video, audio

        and setup-script should probably create:
            ~/.arcan  (~/.arcan/resources ~/.arcan/appl) 

        git clone https://github.com/letoram/arcan.git
        git clone https://github.com/letoram/durden.git
        cd arcan/external/git
        ./clone.sh
        cd ../../
        mkdir build ; cd build
        cmake -DVIDEO_PLATFORM=egl-dri -DSTATIC_SQLITE3=ON -DSTATIC_FREETYPE=ON -DSTATIC_OPENAL=ON ../src

        (dev packages should probbably provide:
         libarcan-shmif, libarcan-shmif-devel)
 
        arcan-xorg:
        need autotools to build.
        xorg-util-macros
        font-util
        libtool
        pkgconf
        pixman-devel
        pkg-config
        xorg-server-devel

        waybridge:
             wayland-devel 

### Important environment variables:

* ARCAN_RESOURCEPATH - can be shared r/o for all users
* ARCAN_FONTPATH - can be shared r/o for all users
* ARCAN_BINPATH - defaults to arcan_frameserver (that maps to afsrv_) but act
	as a prefix for frameservers (eg. ARCAN_BINPATH=test will make the engine use
	test_encode test_decode etc.  ARCAN_APPLBASEPATH - can usually be ignored,
	useful when there are multiple appls that one could switch between, see the
	system_collapse Lua function.
* ARCAN_STATEPATH - set to a user- writeable destination
* ARCAN_APPLSTOREPATH - set to a user- writeable destination
* ARCAN_LIBPATH - hijack libraries and system_load() libraries for extending script interface
* ARCAN_LOGPATH - crash-dumps and output files

There are also a number of platform specific environment variables, mostly
related to debugging.  For linux the key ones are ARCAN_VIDEO_DEVICE,
ARCAN_INPUT_SCANDIR (folder to monitor for allowed device nodes),
ARCAN_INPUT_TTYOVERRIDE, ARCAN_INPUT_DISABLE_TTYPSWAP (alt-f* for swapping
virtual terminals)

### Important arguments:

* \-b - specify a fallback appl from APPLBASE should the running one crash
* \-d - specify database path for user settings
