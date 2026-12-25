# Hull patch to gpui_platform_apple 0.3.0

`gpui_platform_apple` from Zed's standalone GPUI `v0.3.0`, with the renderer half of the glass cutout
in `../gpui` and the changes below. `build.rs` runs cbindgen on the sibling `../gpui` sources, so the
shader header picks up the patched `BorderStyle::Clear`.

- `src/shaders.metal`: `is_opaque_rectangle` excludes `BorderStyle_Clear` quads, so a square-cornered
  cutout is not drawn by the opaque pass.
- `src/metal_renderer.rs`: `glass_cutout_pipeline_state` is the quad pipeline with source factor
  Zero and destination factor OneMinusSourceAlpha, which clears the target where the quad covers.
  `Quads` batches are split into runs of normal and `Clear` quads; `draw_quads` takes a `clear` flag
  to choose the pipeline.
- `src/metal_renderer.rs`: cap a window’s Metal layer at two drawables. A third idle
  2560 × 1600 BGRA surface held another 15.9 MiB on the measured Mac (#7049).
- `src/metal_renderer.rs` starts the instance buffer pool at 64 KiB and keeps up to two free
  buffers after GPU completion. Larger frames use the existing growth path up to 256 MiB.
- `src/metal_atlas.rs` uses 256 × 256 pages for glyphs and icons. Small images share 512 × 512
  pages (1 MiB of BGRA pixels). Images over 512 pixels and glyphs or icons over 256 pixels get dedicated textures.
- `src/metal_renderer.rs`: the layer is also translucent while a cutout quad is in the scene, not
  only while native views are; on an opaque layer the cleared pixels show black.
- `src/display_link.rs`: `report_late_frames` hears of a requested frame still not presented after a
  second, with whether the link was paused, and `src/metal_renderer.rs`'s `last_drawable_ms` says how
  long the latest `nextDrawable()` blocked. Hull logs them; nothing restarts drawing (#7736). A
  resumed link starts the clock and input checks it, so a link that never fires is reported too.
- `src/metal_renderer.rs`: `draw` returns false when `nextDrawable()` gives nothing. The macOS
  window then presents the same scene on the next tick instead of counting it as shown (#7736).

Drop the cutout patch when upstream gains an equivalent.
