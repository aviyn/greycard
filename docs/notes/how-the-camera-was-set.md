# How the camera was set, on the Info card (2026-12-23)

The Info card said a frame's focal length, aperture, shutter, and ISO,
and not the rest of what other editors show from EXIF. It now says:

- **The exposure compensation**, at the end of the exposure line, "ISO
  500 · -0.7 EV", in tenths as a camera shows it. Zero is left out. The
  line is `Shot::summary`'s, so the tooltip over a picture (§842) and
  Develop have it too.
- **The exposure mode, the metering, and the white balance**, on a line
  of their own: "Aperture priority · Pattern metering · Daylight white
  balance". A white balance set by hand is named by EXIF's `LightSource`
  where the camera wrote one, else "Manual".
- **A flash that fired**, on the same line. One that did not is not said:
  it would be on nearly every frame.

A value the file leaves out, or one the EXIF tables do not name, says
nothing. The library index holds the compensation in stops and the tags'
own numbers (`raw::Taking`), and the window puts them in words, so they
are translated as the rest of it is. Schema 42 adds the columns and reads
every file's EXIF again, once: 8.6 s for 3,833 files with their cache
warm.

The 35 mm equivalent, the focus distance, and the firmware are left out,
and the metering is not in the tooltip.
