<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The design generates a 640x480 VGA signal at 60 Hz. The `hvsync_generator` module produces the horizontal and vertical sync signals together with the current pixel coordinates (`pix_x`, `pix_y`). The colour of each pixel is chosen from `pix_y` alone, so the screen shows the five horizontal stripes of the Thai national flag (red, white, blue, white, red in a 1:1:2:1:1 ratio). Outside the visible area the output is black. Each colour channel uses 2 bits.

## How to test

Connect a TinyVGA PMOD to the output pins (`uo[7:0]`) and plug it into a VGA monitor. After reset, the flag should appear automatically. No input is needed.

## External hardware

TinyVGA PMOD and a VGA monitor.
