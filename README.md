# GDPredictiveInputModGeode

Will not be releasing ready-to-run build. Build instructions are below.

A Geode mod for Geometry Dash 2.2091 that saves you from clicking a hair too early.

**Built on experimental Geode v6 branch because current geode release doesn't support 2.2091**
In theory, it should now be ported 100% for geode final release v6 but i havent tested whatsoever

Every time you click, the mod quickly plays out what would happen. If clicking right now would kill you but clicking a tick or two later wouldn't, it holds your click for those few ticks and lets it through at the right moment. If no small delay would save you, it doesn't touch anything and you just die like normal (skill issue).

This is basically just baby aim assist for GD. Haven't done any extensive testing. If you find something wonky with it, please create an **issue** and please attach a **clip** to your issue.

## Modes

Press **F6** in a level to cycle through them (you can rebind it in the mod settings):


Disabled, and then 1-16 ticks (2-16 increments every 2 ticks tho)

GD runs 240 ticks a second no matter your FPS, so 4 ticks is one frame at 60fps, 8 ticks is two and 16 is four.

Works as expected with spider, cube, ufo, basic click modes

Also checks for potentially bad releases in wave gameplay (can be disabled in settings)

## Installing

Figure out how to compile geode v6 branch, then figure out how to compile from this repo, and you're done.

## Heads up

Turn off Click Between Frames if you have it, messes with timing.

Stuff that moves around (move triggers and such) isn't predicted perfectly, so the odd weird decision can happen there.

Inputs near gamemode, speed, mirror or teleport portals are never delayed.

This is basically an input assist, so runs with it on don't count for leaderboards or list submissions (obviously)

## Android port

This branch adds Android (arm32 / arm64, Geode Launcher) support for GD 2.2091.
**All credit for the mod itself goes to [ZakME](https://github.com/ZakME)**; the original project is
[ZakME/GDPredictiveInputModGeode](https://github.com/ZakME/GDPredictiveInputModGeode).
Android port by [DanyahMR](https://github.com/DanyahMR).

Modified on 2026-12-04 (GPL-3.0 section 5a notice). Changes from the original:

- `mod.json`: added `android32` / `android64` targets and listed both developers.
- `Hooks.cpp`: the Windows-only fixed-address hook of `gameEventTriggered` is now used only on Windows; other platforms override it through the bindings. Added a pause-menu button on mobile to cycle the buffer mode (there is no F6 key on a phone).
- `Layout.cpp`: offset checks read from the Windows binary are now compiled only on Windows.
- `.github/workflows/build.yml`: builds Windows + Android 32/64 and packages one `.geode`.

**Status: untested on a device.** The simulator copies PlayerObject physics fields that were verified against the
Windows binary only, so Android behaviour may differ. On a phone, lower *Click-Mode Lookahead* if you see lag.
Use the `self-check` setting to measure prediction accuracy.

## License

GPL-3.0, see [LICENSE](LICENSE). Do whatever you want with it, just keep it open source.