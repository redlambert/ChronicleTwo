# Kazarov overlay

Files here replace or add to their copies in `tools/kazarov` (the Kazarov submodule) before the Switch and Windows
builds, so Kazarov updates and fixes ship without a Kazarov fork or a submodule pin change. The folder tree matches
Kazarov's. `.github/workflows/switch.yml` and `.github/workflows/windows.yml` copy this folder's subfolders over the
submodule in their "Apply the Kazarov overlay" step (this README stays here). The port's code depends on the
overlay, so a build without that step fails to compile.

The submodule stays pinned at e0bce419. Every file here is a whole copy of Kazarov's file at upstream commit 584cd2e
(the pin upstream ChronicleTwo uses), so after the overlay step the build matches Kazarov 584cd2e, plus this port's
changes below. Kazarov deleted no files between the two commits. If the overlay base moves, recopy every file Kazarov
changed and redo these changes on the new versions.

- Kazarov 584cd2e: upstream's Switch performance work (specialized alpha draw pipelines, the NAK fsetp Mesa patch,
  fewer held frames, occlusion pre-pass on by default for the Switch, first-effect setup)
- Screen wait overlap (fix v1): a light render lease may run while the renderer waits for the screen's refresh
  (`include/gfx/gfx.hpp`, `include/gfx/context.hpp`, `src/cpp/gfx/thread.cpp`, `src/cpp/gfx/renderer.cpp`)
- Copy and blit work (the big Kazarov project, part 1), all on the render thread's side of each grab and blit:
  - Native blits: a scaled colour blit is drawn with a small pipeline of its own (`blit.vert`, `blit.frag`) instead
    of `vkCmdBlitImage`, which NVK runs as a heavy meta draw. Same pixels, mirroring included; `KZ_NATIVE_BLIT=0`
    turns it off. The display image now has a bindless slot (3) so it can be blitted from; textures start at 4
    (`include/gfx/context.hpp`, `src/cpp/gfx/draw.cpp`, `src/cpp/gfx/pipelines.cpp`, `src/cpp/gfx/renderer.cpp`)
  - Copy scratch image: work within one image (the game's blur and glow passes) goes through one kept scratch image
    with a bindless slot of its own (4; textures now start at 5), so it makes no image and a scaled blit within one
    image is drawn natively too instead of going through the driver's blit. A smaller per-size pool remains for
    images too large for it (`include/gfx/context.hpp`, `src/cpp/gfx/draw.cpp`, `src/cpp/gfx/renderer.cpp`,
    `src/cpp/gfx/shaders/blit.frag`)
  - Copy timing: with `KZ_PERF_LOG=1`, a "timing copies" line each second gives the count and render-thread time of
    copies, driver blits, native blits, self-copies, self-blits and depth copies (`src/cpp/gfx/draw.cpp`,
    `src/cpp/gfx/renderer.cpp`)
  - Tests: `src/cpp/tests/gfx_native_blit_test.cpp` checks native blits against driver blits
- Present queue depth (the big Kazarov project, part 2): the Switch prior-Presented gate can let one more present
  wait in the screen's queue (`gfx::SetPresentQueueDepth(2)`), waiting for the present before last instead of the
  last one. A busy frame pair then gets both of its screen refreshes of work, at one refresh more latency. The port
  sets it from Display settings, Frame pacing (Smooth is 2, Low latency is 1). The depth is fixed for each admission,
  so a settings change takes effect cleanly at the next present (`include/gfx/context.hpp`, `include/gfx/gfx.hpp`,
  `src/cpp/gfx/renderer.cpp`)
- Screen frame tracking: with `gfx::SetScreenFrameTracking(true)` the prior-Presented gate records each image it saw
  reach the screen, with the screen's own queue and scanout times (`gfx::TakeShownScreenFrames`), and
  `gfx::LastQueuedScreenFrame` names the image a present just queued. The port's frame trace
  (`DC2_FRAME_TRACE=1`) writes them beside its own record of each present
- Outline body tiles: a tick render cuts each large outline body composite to the 16-unit cells its meshes touch, as
  the offset copies already were, when nothing later reads the main target's alpha and the body writes no depth.
  The body's empty texels blend to the pixel already there, so the picture is the same. `KZ_OUTLINE_BODY_TILES=0`
  turns it off (`src/cpp/gfx/displaylist.cpp`)
- One-pass outline composite: a 2D draw with `DrawState::outline_composite` draws an outline image's four offset
  copies and its body in one pass (`outline_composite.frag`, dual-source blended), so the target is read and
  written once instead of five times. Each layer covers only the pixels whose sample lands inside
  `DrawState::outline_box`, as its own quad would; a bounded display render narrows that box to the region's
  cleared rectangle. `gfx::OutlineCompositeAvailable` reports whether it is on (it needs the bindless path); the
  port turns it off with `DC2_OUTLINE_ONE_PASS=0` (`include/gfx/gfx.hpp`, `include/gfx/context.hpp`,
  `src/cpp/gfx/draw.cpp`, `src/cpp/gfx/pipelines.cpp`, `src/cpp/gfx/displaylist.cpp`,
  `src/cpp/gfx/shaders/draw_body.glsl`, `src/cpp/gfx/shaders/outline_composite.frag`)
- Texture converter, partial swizzle blocks: the data extractor (`src/rust/textures.rs`, built into the Windows
  build's `dc2data.exe`) and the Python converter (`scripts/kazarov_textures.py`) now unswizzle an 8-bit picture
  whose height ends in a half block (8 rows), which uses the first half of the block layout. Kazarov left such
  pictures linear, which scrambled them; Max's 128x680 face sheet in event e240 broke his face in the giant fish
  scene. Extract the game data again with a Windows build that has this fix to get the corrected textures
