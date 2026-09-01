# RRFont

We currently use RREFont for font definitions and text rendering.

Make sure the `CONVERT_PL_CHARS` in `RREFont.h` is set to 0 else character mappings screw and you are going to get corrupt screen rendering for certain characters.

When the library downloads/updates, this will be set as 1.