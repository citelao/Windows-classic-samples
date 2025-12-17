# Window Placement Sample

These samples, and the header files under `cpp\inc`, are intended to simplify
storing & restoring app window positions between launches. For example, storing
the position when a window closes and using it to pick an initial position when
the app launches.

These headers are described in more detail in these associated readme pages:

 - [RememberingWindowPositions.md](RememberingWindowPositions.md)
 - [Win32Concepts.md](Win32Concepts.md)

## Samples

### SaveRestoreSample

This app creates a window that launches where it was when last closed, using
the helpers in [PlacementEx.h](cpp\inc\PlacementEx.h). It also exposes options
that the user can choose, which change this initial position based on personal
preference.

### FullScreenSample

This app creates a window that can enter FullScreen mode, where it covers the
whole monitor (including the taskbar) and has no title bar. Users expect exiting
FullScreen mode to behave similarly to minimize/maximize (in addition to
remembering window positions between launches), and this sample uses
PlacementEx.h helpers to do both.
