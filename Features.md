This page attempts to give an overview of the features present in the engine:

## Graphics:
 * Image loading / saving
 * Chain-able animations and transformations (scale, rotate, blend)
 * Shaders
 * Multipass offscreen rendering
 * 3D models
 * Selection/Picking
 * Asynchronous processing
 * Multi-tiered Scene-graph
 * Text Rendering (with emojii)

## System:
 * Lua scripting (controls I/O routing, window placement, connection management, ...)
 * Database- driven configuration interface
 * Process separated management of security sensitive or crash prone tasks
 * Terminal emulator
 * Led Controllers
 * API for custom text user interfaces
 * Server crash recovery
 * Script switching (handover in case of script errors)
 * Crash Recovery
 * Protocol service for Xorg
 * Protocol service for Wayland
 * Opt-in external support for: Clipboard-management, Color control, Input injection

## Video/Display Management:
 * Multiple displays
 * Resolution switching
 * Power state controls
 * Multi-DPI rendering
 * Head Mounted Displays
 * Low Level interfaces (KMS/GBM)
 * High Level interfaces (SDL)

## Audio:
 * Streaming
 * Sample Playback
 * Recording / Capture

## Multimedia:
 * Video decode
 * Video encode/streaming

## Input:
 * Multiple keyboards, mice
 * Joysticks
 * Touch, Tablet
 * Special sensors (positional, ...)
 * Hotplug

## Networking:
 * VNC sharing
 * LAN discovery / message passing

## Misc:
 * Support for VR devices
 * Dedicated QEMU backend
 * Dedicated SDL2 backend
 * Dedicated Libretro backend