This page covers the networking strategy, and act as a planning document
outlining the features and provisions for the networking support planned
as the focus target for the near-future 0.6.x series of releases.

[Feature Plan](#plan)

# High-Level

There are multiple layers that will receive networking support, all as an
opt-in and provided by (primarily) external tools. These layers are:

1. [Input Devices](#input)
2. [Clients](#clients)
3. [Appl-low](#appl)
4. [Appl-high](#vnc)
4. [AGP](#agp)

A big design difference to other display systems is that Arcan separates
between a local API (arcan-shmif) that relies on the C ABI of the local OS as
an overlay on shared memory - to implement near all of its communication.

Accepting some loss in functionality (file-descriptor passing based large
buffer transfers), all communication can, post initial setup, work without
any system calls allowing for more precise per-client sandboxing.

In [SHMIF](wiki/Shmif) there are some specific considerations that were
made to favour networking:

1. Audio - Buffer transfer model also include audio data per allocated
   container, allowing mixing / device routing to be performed later.
2. Synchronization tied to allocation - The API and communication is
   asynchronous except for allocations (including resizing) which act as
   synchronization barriers.
3. Segment-types - Each segment (losely comparable to a 'Window') carries
   an abstract type ('game', 'media', 'tui', ...) to allow domain specific
   compression- and compression- related parameters (bias for latency,
   buffering, ...).
4. Per-Allocation Density - A segment carries its own, dynamically
   changeable density- and fonts for mixed-DPI output purposes. Migrating
   a local client or even window to a networking translation service can
   thus adapt/alter its DPI to match that of the remote display server.
5. Migration - As part of [Crash Resilience]((https://arcan-fe.com/2017/12/24/crash-resilient-wayland-compositing/)
   each client is continuously tested/expected to be able to renegotiate
   its allocations on a 'RESET' or 'MIGRATE' event - allowing it to jump
   between different display servers, e.g. a main and a local network
   proxy.
6. Connection Points - The ARCAN\_CONNPATH (comparable to X DISPLAY=:number)
   allows for a near infinite number of local shmif servers to be running
   in tandem, yet are 'consume-reopen' on use to allow fine-grained rate
   control.
7. Dynamic Decorations - To avoid mixing content types in the same allocation,
   decorations, e.g. border, shadow, titlebar, scrollbar are server-side
   default (including abstract labels for mouse cursors) and thus do not
   need to be transfered. Titlebars can be requested to be client provided,
   but a client always need to handle the case where such a request is denied.

These, combined with the libarcan-shmif-server library should be more than
sufficent to cover all desired networking features.

# Input Devices <a name="input"></a>

A 'remote' input device provides similar facilities to what virtual KVMs like
<a href="https://en.wikipedia.org/wiki/Synergy_(software)">Synergy</a> would.
The arcan platform layer that provides the running 'Appl' (WM) events to the
\_input handler is normally the only one that is allowed to enqueue events of
the EVENT\_IO type and it is masked out for all external clients.

By opening a connection point where this mask is removed using <a
href="https://github.com/letoram/arcan/blob/master/doc/target_flags.lua">target_flags</a>,
the connection- specific event handler will start accepting input events that
act just like any other input device, but are routed to the connection specific
event handler and can be multiplexed unto the normal input handler

```Lua
local vid, aid = target_alloc("test",
    function(source, status)
    	if status.kind == "input" then
		      _G[APPLNAME .. "_input"](status)
			end
	  end
```

or forwarded to a specific client as normal via <a
href="https://github.com/letoram/arcan/blob/master/doc/target_input.lua">target_input</a>,

For the client side, the <a href="https://github.com/letoram/arcan/blob/master/tests/frameservers/ioinject/ioinject.c">
ioinject</a> example shows how the input sample synthesis would work.
A similar pattern also applies to user-data IPC (clipboard), see the
<a href="https://github.com/letoram/arcan/blob/master/src/tools/aclip">Aclip</a> tool.

Replace the client with a networking version and we are all set in that area.

# Per-Client <a name="clients"></a>

No direct change to the client side is really needed, as the connection point
and migration mechanisms from connection setup and crash recovery works to
redirect a client to a network translation service. Similarly, the contents
of a buffer are typed to defer the compression selection parameters to this
service.

The change needed to noticeably improve bandwidth are two-fold. One is to
extend the buffer packing formats to cover invocations to the format selected
for [AGP](#agp).

The second, which comes with additional benefits, relates to [TUI](#tui) with
the built-in terminal emulator as the prime test example. It covers getting a
stronger, more network friendly, middle ground for multimedia- UIs which
preserve segmentation and has a text-biased packing format.

# Appl-low level ("ALT")

The Lua API (and the documentation) is slowly being rewritten to have a more
autogenerated-serialization friendly definition. Combined with the facility for
system-wide support scripts, a support script will be added that provides
proxy- overrides for all built-in function calls with packing that is derived
from the documentation.

This allows the Appl to be decoupled from the Lua VM inside the Arcan process
and moved to a separate local process. The primary use for this is to
replicate the external WM model from Xorg without the synchronization problems
that otherwise entail.

The secondary use for this is to allow arcan-native appls to run _remotely_ in a
thin-client like manner, as a fallback if simply tranferring the scripts
themselves would be undesired for security reasons. Since animations etc. is
clocked separately from the display, the network clock can be provide a near
seamless transition (assuming latency of the lower ~25Hz clock. The 'arcan\_lwa'
build is then used as a local renderer for these commands, allowing sandboxed
interpretation of the 'draw commands'.

# Appl-high level 'VNC-like'

This feature is already in place (and has been since about ~2012-2013) via the
'encode' frameserver. Combined with the <a
href="https://github.com/letoram/arcan/blob/master/doc/define_recordtarget.lua">define_recordtarget</a>,
the appl can define multiple arbitrary subsets of clients with separate
composition rules and filters. These subsets gets rendered off-screen and
forwarded to the 'encode' frameserver which implements VNC- style compression
and serving.

# AGP

All rendering done in arcan and arcan\_lwa binaries go via an abstracted low
level drawing system called 'agp', with backends in GL21 and GLES3. AGP covers
about 50 drawing functions and is a minimal subset of the features that
something like a full GL stack would provide. It carries much less state and
synchronization than GL, yet provides enough functions for the data
visualization and rendering done in durden/safespaces/senseye and so on.

A special arcan build that can act as a local renderer, and a mode switch for
the normal arcan binary would allow remote low-level remote networked rendering
similarly to what GLX would provide, sufficient enough for most 2D UI and 3D
data visualization purposes - only complex games and the likes would need more
opaque 'compressed buffer streaming', which the other networking modes
already cover.

# Feature Plan<a name="plan"></a>

Milestone 1 - basic features

- [x] Basic API (p)
- [x] Control (p)
- [x] net (TCP) (a)
- [x] Uncompressed Video / Video delta (p)
- [x] Uncompressed Audio / Audio delta (p)
- [x] Compressed Video (p)
	-  [x] x264 (p)
	-  [x] D-PNG (d- frames is Zlib(X ^ Y) (p)
- [x] Raw binary descriptor transfers (p)
- [x] Subsegments (p)
- [x] Basic authentication / DH / Cipher (blake2+chacha8+x25519) (ap)
- [x] One-time password for key-auth (p)
- [x] TUI- text channel (p)
- [x] ARCAN\_CONNPATH=a12:// handover support (ax)
- [x] Add to encode, remoting (x)
- [x] Complete naive-local key-store management (a)

Milestone 2 - closer to useful (0.6.x)

- [ ] Cache process / directory for file operations (a)
- [ ] Interactive compression controls (a)
- [ ] Block push-segment types (DEBUG) (a)
- [ ] Event key-code translation (evdev, sdl, ... to native) (a)
- [ ] Basic privsep/sandboxing (a)
- [ ] External key-provider / negotiation (a)
  -  [ ] FIDO2 (through libfido2) (a)
- [ ] Preferred-hosts list migration / handover (a)
  - [ ] Config for retry limits, sleep delays and backoff (a)
- [ ] Output segments (p)
- [ ] Compression Heuristics for binary transfers (entropy estimation)(p)
- [ ] Pipe pack/unpack option (a)
- [ ] Quad-tree for DPNG (p)
  - [ ] Tile-map and caching (p)
	- [ ] Evaluate if LZ4 is a better fit than DEFLATE
- [ ] Jpeg-XL progressive mode (p)
- [ ] Frame Cancellation / dynamic framerate on window drift (p)
- [ ] vframe-caching on certain types (first-frame on new, ...) (p)
- [ ] vframe-runahead / forward latency estimation (a)
- [ ] (Scheduling), better A / V / E interleaving (a)
- [ ] Passthrough of compressed video sources (a)
- [ ] Traffic monitoring tools (re-use proxy code + inherit mode) (x)
- [ ] Splicing / Local mirroring (a)
- [ ] Rekeying / Key Deletion (Forward Secrecy) (p)
- [ ] Add TUI- mode for -net with statistics / controls (a)
  - [ ] Show unauthenticated public keys as QR code in window (a)
- [ ] Fexec(self) handover on completed negotiation (p)(a)

Milestone 3 - big stretch (0.6.x)

- [ ] Embed binary transfer progress into parent window (p)
- [ ] Dynamic audio resampling (p)
- [ ] Media- segment buffering window, controls and progress (p)
- [ ] UDP based carrier (UDT) (a)
- [ ] 'ALT' arcan-lwa interfacing (px)
- [ ] 'AGP' level- packing (px)
- [ ] Optimized version of ChaCha / BLAKE (avx, neon, ...) (p)
  - [ ] Evaluate in-place merged encrypt+mac instead of enc then mac
- [ ] ZSTD with dictionary on whole source (p)
- [ ] Subprotocols (p)
  - [ ] VR
	- [ ] HDR
	- [ ] 3DOBJ
	- [ ] Open3DGC
- [ ] Defered input oscillator safety buffer (a)
- [ ] Per stream-type key (p)
- [ ] Externalize A/V decoding (p)
- [ ] Dynamic encoding parameters (p)
- [ ] Side-channel Resistance (ax)
- [ ] Directory/Rendezvous Server (axp)
- [ ] Add to afsrv\_net (x)
- [ ] Fast-forward known partial binary transfer (resume)
- [ ] Resume- session from different IP (ap)
- [ ] N-Key connection-unlock and monitors (a)
- [ ] Clean-up, RFC level documentation (p)