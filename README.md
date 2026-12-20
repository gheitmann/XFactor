# X-Factor for MediaPortal 1.39

Unofficial port of the **X-Factor** skin (R683 by cul8er) to MediaPortal 1.39,
x86 and x64. X-Factor is a 1280x720 skin with a bottom tile main menu, top
clock bar, fanart home backgrounds and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `XFactor-1.0.1.0-MP139.mpe1`, 43,519,722 bytes, 1,778 files |
| Extension GUID | `040bdfd2-651b-4f29-946f-04d73ac46d8e` |
| SHA-256 | `899bbfcf2cdd7aedd4cf351f88cdcdbecd335da3053281e149fd4f279bad16f0` |
| Version | 1.0.0.999 |
| Source | Original X-Factor package (link_id=22, R683) |
| Static audit | 384 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts |
| Client test | x64 and x86: `Main: Skin is XFactor using theme Skin default`; Basic Home renders top clock bar and bottom menu tiles (Photos, Music & Radio, Movies, TV, Games & Sports, Plugins), Movies selected |

## Port changes

- Skin `references.xml` version raised from 1.1.0.0 to 1.4.0.0 so MediaPortal
  1.39 accepts X-Factor instead of falling back to Titan.
- Added minimal `common.overlays2.xml` and `common.window1.xml` include stubs
  for legacy plugin window XMLs.
- Mapped unknown font names (`font20`, `font101`, `xfactor11/12/13/16/18`,
  `dingbats`) to existing X-Factor fonts.
- Copied missing textures from the 1.39 reference skins where available;
  remaining unresolved names are plugin-provided or legacy plugin window assets.
- Included default `%Config%\XFactor.xml` and `%Config%\XFactorMenuSelector.xml`.
- Legacy 2010 bundled plugins are omitted (XFactor, XFactorMusicInfo,
  FanartHandler, XFactorMenuSelector, InfoService). The Basic Home menu is
  defined by the X-Factor skin itself and works without them; fanart,
  weather and menu-selector integration require a 1.39-compatible plugin.

- Legacy `<type>togglebutton</type>` controls mapped to `<type>button</type>`
  (unknown control in 1.39).

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`XFactor-1.0.1.0-MP139.mpe1`, then select **XFactor** in the skin settings.

Origin and licence: see `NOTICE.md`.
