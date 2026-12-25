# Hull patch to gpui_platform_macos 0.3.0

`gpui_platform_macos` from Zed's standalone GPUI `v0.3.0` with the window half of two changes in
`../gpui_platform_apple` (#7736), all in `src/window.rs`:

- A frame that got no drawable is not counted as presented. The next display-link tick asks for a
  presentation, so the same scene is drawn again.
- Input events report a frame that has been waiting more than a second.
