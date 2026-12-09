# quest-assignment-4
# Assignment 4: Build and Deploy to the Quest

**Headset:** Meta Quest 3
**Built on:** macOS, Unity 6.5 (6000.5.9f1), Meta XR All-in-One SDK v210

## Video
[Watch the demo](YOUTUBE-LINK-HERE)

## What it does
A VR scene with head tracking, hand tracking, and controller tracking.
You can walk around and pick up a cube with your hands using Meta's Grab Interaction.

## How it was built
- Meta XR Building Blocks: Camera Rig, Controller Tracking, Hand Tracking, Grab Interaction
- Built and deployed with Build and Run over USB (Mac, so no Link mode)

## Notes
Meta's `Meta/Lit` shader failed to compile with Unity 6.5 (its custom ShadowCaster pass).
I embedded `com.meta.xr.sdk.core` in `Packages/` and removed that pass so the build succeeds.

## APK
See the Releases page.

## Sources
- Meta first app tutorial and Building Blocks docs (linked in the assignment)
