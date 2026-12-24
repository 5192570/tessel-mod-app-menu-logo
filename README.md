# App menu logo

A mod for the bar of the [Tessel](https://github.com/GloriousEggroll/tessel-desktop) desktop, for use with tessel-mods. It
shows a picture of your choice on the menu button instead of the Nobara logo, which is built into Tessel's dock and so does
not change with the icon theme.

Its one option, **Picture**, is

- four green squares, drawn for this mod, or
- a picture file of yours: SVG, PNG, JPG, WebP, ICO, GIF, BMP, TIFF, PSD and some more.

Except for SVG files, transparent edges are trimmed and the picture gets the same space around it as the bar's other icons. In an
SVG, leave about a tenth of the size free on each side. A background in one colour, like the white of a JPG, stays visible.

A copy of your file is used, so you may move or delete the original. If you change it under the same name, switch the mod off
and on again.

Needs tessel-mods 0.4.0 or newer, and python3-pillow for pictures other than SVG. Tested with tessel-dock 0.1.0-53.

Not made or endorsed by the Tessel project. Licence: GPL 3 or later.
