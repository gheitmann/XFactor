# X-Factor for MediaPortal 1.39

Unofficial port of the **X-Factor** skin (R683 by cul8er) to MediaPortal 1.39,
x86 and x64. X-Factor is a 1280x720 skin with a bottom tile main menu, top
clock bar, fanart home backgrounds and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `XFactor-1.0.1.1-MP139.mpe1`, 58,611,106 bytes, 2,306 files |
| Extension GUID | `040bdfd2-651b-4f29-946f-04d73ac46d8e` |
| SHA-256 | `3bf2eba4f8e8ddb15f3ffa6b230858a10c0a14fbabece3fff4b28fa8fafa7bdb` |
| Version | 1.0.1.1 |
| Source | Original X-Factor package (link_id=22, R683) |
| Static audit | 196 ingested XML parse, 0 parse errors; one unresolved import `common.overlay.xml` (not shipped by XFactor, no runtime skin error) |
| Client test | x64 and x86: `Main: Skin is XFactor using theme Skin default`; Basic Home renders top clock bar and bottom menu tiles (Photos, Music & Radio, Movies, TV, Games & Sports, Plugins), Movies selected; P4 plugin sweep 56/56 windows open on both architectures, 0 skin errors |

## Plugin layout ownership (1.0.1.1)

The plugin layouts and media that plugin packages used to install under
`%Skin%\XFactor` are now part of the skin package: 528 missing payload files
were taken from the plugin packages (no files invented), and
`movingpictures.xml` and `TVSeries.xml` received the plugins' invisible
compatibility stub controls. Six plugin packages still log missing control ids
against XFactor's own older layouts (MovingPictures, MP-TVSeries, MPEIPlugin,
MyEmulators, MyPrograms, ShowTimes) and keep their own layouts until the
XFactor layouts define those controls.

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
`XFactor-1.0.1.1-MP139.mpe1`, then select **XFactor** in the skin settings.

Origin and licence: see `NOTICE.md`.
