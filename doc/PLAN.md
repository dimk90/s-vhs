
##  Backlog

- [x] Add one column padding to status line with spinner.

- [x] Fix one gray bar (cursor) during `Highlight`:
	- The highlighted are is orange as it supposed to be plus one extra gray bar (cursor?).
	- Check pi-context-view/filtering for example.

- [x] Fix padding/margin difference between `asg` and `agg`:
  - Check gif and svg from examples/themes for padding difference: examples/themes/asciinema.gif vs examples/themes/asciinema.svg

- [x] Add pause (`space` or `pause` keys) for the watch mode.
  - Press `space`/`pause` key to continue.
  - No buffering continue from live recording.

- [ ] Add optional arguments for renderer (pass via Render function)

- [ ] Change skill installation to npx.
	- [ ] Check if gh doesn't work without authentication.
	- [ ] Follow TUI from npm skills add marimo-team/marimo-pair

- [ ] Update to the new `asg`  version:
	- [ ] Add font embedding support for SVG when new version of `asg` released.
	- [ ] Suppress synthetic symbols by default.
	- [ ] Check if the fix works for any font spacing, not only 0.5em and 0.6em.
  - [ ] Update Animated SVG issues document.

- [ ] Open an upstream `agg` issue: make its fixed padding (one cell left and right, half a row above and below) configurable with a `--padding` option. 
  - Once released, apply `SetPadding*` to GIF, WebP, MP4 and WebM.
