# X-Factor for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/x-factor
- Original author(s): cul8er
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **X-Factor** skin (R683 by cul8er) to MediaPortal 1.39,
x86 and x64. X-Factor is a 1280x720 skin with a bottom tile main menu, top
clock bar, fanart home backgrounds and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `XFactor-1.0.1.5-MP139.mpe1`, 58,611,380 bytes, 2,306 files |
| Extension GUID | `040bdfd2-651b-4f29-946f-04d73ac46d8e` |
| SHA-256 | `9409767a9a48a1a1eec864443f578cb5da53185a8c684572aede2cf9fe85eaa3` |
| Version | 1.0.1.5 |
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

1.0.1.2 installs the adopted compatibility stub layouts for `movingpictures.xml`
and `TVSeries.xml` (1.0.1.1 still carried the pre-stub members); MovingPictures
and MP-TVSeries no longer log missing control ids. P4 x64: 53/56 plugin windows
open (same three pre-existing sweep failures MultiShortcut, MyMenu, Xtreme),
0 skin errors. Open conflicts now 4: MPEIPlugin, MyEmulators, MyPrograms,
ShowTimes.

- 1.0.1.5: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
1.0.1.4: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: View-As is a menubutton (control 2), Switch View moves to the views menubutton (control 5), Refresh becomes control 4, and the window carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids or button type conversion errors for XFactor. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.

1.0.1.3 adds the invisible MyEmulators compatibility stub control 9 (`headerText`)
to `myEmulators.xml` from the plugin layout; MyEmulators no longer logs missing
control ids. Open conflicts now 3: MPEIPlugin, MyPrograms, ShowTimes.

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
`XFactor-1.0.1.5-MP139.mpe1`, then select **XFactor** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.0.1.6)

The skin now owns the ShowTimes layout: `tree/skin/XFactor/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.0.1.6 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.0.1.7)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/XFactor/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.0.1.7 rebuilt with the replaced layout member(s) (tree/skin/XFactor/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.0.1.8)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/XFactor/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/XFactor: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.0.1.8 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.0.1.9)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.0.1.9 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.0.2.0)

Round-2 plugin layout fixes for MediaPortal 1.39: `hiddenmenu_tab_up.png`, `MyConnect4.xml`, `MyFrustration.xml`, `MyHexxagon.xml`, `MyYahtzee.xml`, `SleepControl.xml`, `mpNZB.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.0.2.0 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.0.3.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.0.3.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.0.3.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.2)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the view panels bound to #WorldWeather.View / #WorldWeather.ConditionView.
* File Explorer_main.xml: defaultcontrol 1 pointed at a non-existing control; set to the left file list (control 3).
* Add stdKeyboard.xml (window 1002) and Media/white.bmp; the skin had no virtual keyboard layout.
* myalarm.xml / myalarmdetails.xml: use window ids 50900 / 50901 instead of the obsolete 5000 / 5001.
* Package 1.0.3.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
