Though the VR support is still in its infancy, it's far enough that it is possible to experiment with. To get VR working, you need a device that is working with [OpenHMD](https://github.com/OpenHMD/OpenHMD) so make sure that the examples/simple is working before you move on.

## Setup
You need to build the [vrbridge](https://github.com/letoram/arcan/tree/master/src/tools/vrbridge) which is a separate process that gets access to the VR subprotocol. The reason for the separation is to make it easier to debug, and separate something as volatile as device access into a process of its own.

For scripting, the most important functions right now are [vr_setup](https://github.com/letoram/arcan/blob/master/doc/vr_setup.lua), [vr_metadata](https://github.com/letoram/arcan/blob/master/doc/vr_metadata.lua), [vr_map_limb](https://github.com/letoram/arcan/blob/master/doc/vr_map_limb.lua)

The basic setup is simple:

```Lua
vr_setup("args_go_here", function(source, status)
    print(status.kind)
end)
```

To be able to debug the bridge itself, you can either just attach to the process - or if you need control at the initialization stage, set the argument string to "debug". It will then spinlock on a volatile flag after launch, so you can attach to the process and release the flag when you are ready.

For vr_setup to work, you need to reference the bridge in the ext\_vr key in the 'arcan' (or arcan\_lwa if you are running nested for ease of debugging) appl in the configuration database.

## Setting up a suitable 3D pipeline
incomplete, use camtag\_model, define\_rendertarget, alloc_surface

## Barrel Distortion
incomplete (use vr\_metadata), two options, fragment shader only (blergh) or distortion mesh (via 

## Mapping Limbs
incomplete (create models and use vr\_map\_limb)
