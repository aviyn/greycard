# The zoom kept between frames (2026-12-11)

Issue 540 asked to keep the zoom and the place when moving to another
frame, to check a burst for focus at 1:1 without zooming in again on
each frame; discussion 311 asked that a frame zoomed into earlier come
back where it was left, as Lightroom does. Until now the two modes
disagreed: Develop opened every frame fitted (`placeholder_arrived`,
and the landing's "gives way, fitted"), while Cull's loupe on the
camera's JPEGs kept the zoom and the view's center as a pixel,
centering a frame of another size. Cull drawn Developed opens frames
as Develop does, so it fitted too.

## The setting

**Keep the zoom between frames**, in Settings, Interface, under
WORKSPACE, off by default. Off, nothing changes in either mode. On,
Develop, Cull on the camera's JPEG and Cull drawn Developed follow one
rule: the zoom of the frame left carries, a fit as a fit, and the place
is the frame's own from earlier in the session if it has one, else the
same spot of the frame as the one left. Cull's compare of 2 or 4 frames
lays its tiles out as before. Space and Z from the fit view still go to
the camera's focus point: nothing is carried from a fit.

Off by default because a fitted frame on arrival is a deliberate rule
in Develop: a frame chosen shows whole first, and the camera's JPEG
standing in is often a small one, drawn enlarged until the develop
lands. Who turns it on is checking detail and wants the scale kept.

Kept as `keep_zoom` in settings.json, written as the switch is
flipped, as Show actual pixels is.

## The same spot, as fractions of the frame

The place is noted as fractions of the frame laid out (the view's
center over the frame's size), not as a pixel. Frames of one size land
on the same pixel either way; a portrait among landscapes, a cropped
frame, or another camera's frame lands on the same part of the picture
rather than on a pixel that may not exist or means another place. The
zoom number carries as it is, so 1:1 stays 1:1 of whatever is drawn.
In Cull that is the camera's JPEG, in Develop the develop; a step from
Cull to Develop at 1:1 changes scale, as it always has.

A frame left at a zoom notes its place by its frame key (path and
version), for the session only, never in a sidecar; a frame left at a
fit forgets nothing. A file moved or renamed takes its place with it.

## Noted on leaving, taken on the first layout

`viewport::leaving` runs before the open frame changes, wherever it
changes: `cull_select`, and in Develop `open_frame` and `pick_pending`.
It reads the view only if the picture laid out is that frame's own
(the loupe's layout in Cull or for a stand-in, else the render's), so a
frame stepped through before its picture came, the picture before
still held on screen, notes nothing and passes on the view carried to
it.

The view carried waits in `Develop::arriving` for the frame it was
carried to, and goes when another frame is chosen. The first layout of
that frame's own picture takes it: the camera's picture standing in
(`cull::lay_out_current`), whose zoom `placeholder_arrived` keeps
instead of fitting and which the develop then takes on as a zoom chosen
on the stand-in (`stood_view`); or, with no stand-in, the develop
itself (`frame_on_show`), the landing keeping the zoom instead of
fitting. Cull's loupe takes it in the same layout.
