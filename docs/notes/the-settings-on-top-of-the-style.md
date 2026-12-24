# The settings on top of the camera's style (2026-12-23)

Info's card names a frame's picture style or film simulation (issue 616).
On a Fujifilm raw the simulation is only the start of the camera's look:
the card now has a line under it for what was set on top, "DR400, Color
+2, Chrome Strong, Highlight -2, WB R+2 B-5".

The camera match already reads most of these, for the name of a recipe's
group (`CameraStyle::recipe`), but a recipe is there only at DR100, since
a higher range bends the tone, and is none at all when one value is not
known. A line to read has neither limit, so it is a value of its own,
`CameraStyle::settings`: at any dynamic range, neutral settings left out,
and a value we do not know left out with the rest still said. The words
and their order are the recipe's. It adds three things a recipe does not
have:

- The dynamic range above 100%, chosen by hand or by the camera's Auto.
  D-Range Priority is in the style's name already.
- The grain, its roughness and size.
- The white balance shift, red then blue. The file keeps the menu's steps
  times 20, so R+2 B-5 is 40 and -100; a value that is not whole steps
  within the menu's nine is left out.

Checked against a separate read of the tags in about 1,900 X-T5 raws: every
frame's dynamic range agreed, and the recipes their owner had set read
back as they were set.

The library index holds the line in `files.style_settings` (schema 41),
beside the style, so the grid and the Loupe have it without opening a
file. The step marks every RAF's maker note to be read again, once; on
that library of 3,833 files the pass took 3.6 s. On the card a setting is
kept whole where the line wraps.

Sharpness, noise reduction, Clarity, and other makers' settings are left
out.
