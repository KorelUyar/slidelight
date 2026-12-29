# Slidelight

**Your trackpad has edges. Use them.**

Slide along an edge of the trackpad and the volume changes. Tap a corner twice and the music stops. You choose what each of
the four edges and four corners does. Slidelight is a free app for the Mac, in English and German.

This repository holds the downloads. The page with pictures: [slidelight.uyarid.com](https://slidelight.uyarid.com)

## What it does

- **Slide along an edge:** volume, brightness, keyboard light, zoom, tabs, undo, skipping in a song, desktops, scrolling, the
  text cursor, or two keys of your own.
- **Tap a corner twice:** play and pause, mute, microphone, screenshot, Mission Control, dark mode, lock. Or open an app, run a
  shortcut, press keys, insert a text.
- **Any key,** also the ones macOS already uses, and several after each other.
- **Something else in every app,** if you like: change one zone for an app, and the others stay as they are everywhere.
- **Each trackpad its own,** if you use two.
- **Every zone as large as you want it:** drag its border.
- **Feel it:** the trackpad vibrates while you slide and clicks at a double tap. Off, light, medium or strong.

## Private

No account, no tracking. Touches stay in memory: they are never saved and never sent. Slidelight goes online only to ask this
repository once a day whether there is a newer version, and you can switch that off. It sees the keys you press only while you
record a shortcut. The source code isn't public.

If something goes wrong, the window can copy the last ten seconds of touches as text. That happens only when you click it, and
the text goes nowhere but your clipboard.

## Install

Needs macOS 14 or later. Tested so far only on macOS 27.

1. Download `Slidelight.dmg` from the [latest release](https://github.com/KorelUyar/slidelight/releases/latest), open it and
   drag Slidelight onto Applications.
2. Open it. macOS says it can't check the app: Slidelight is signed, but not notarised by Apple. Click Done.
3. In System Settings → Privacy & Security, scroll to Security and choose **Open Anyway**.
4. The first start explains the one permission it needs. **Accessibility** keeps a double tap in a corner from clicking as well,
   and lets Slidelight press keys for you. Volume and brightness work without it. For skipping in Music or Spotify, macOS asks
   once whether Slidelight may control that app.

## Good to know

- **It reads the trackpad through a part of macOS that Apple doesn't document.** A new macOS can break that, until there is an
  update.
- **If Slidelight quits or crashes,** the trackpad is as before.
- **To remove it,** quit Slidelight and drag it to the Trash. You can take away the permission in System Settings → Privacy &
  Security.

## Something wrong?

[Open an issue](https://github.com/KorelUyar/slidelight/issues) and say which macOS and which trackpad you have, and what you did.

Slidelight is free to use, at work too: see [LICENSE.txt](LICENSE.txt). It is made by [KorelUyar](https://uyarid.com), next to
[Rewarp](https://rewarp.uyarid.com) and [SeeSwitch](https://seeswitch.uyarid.com). Mac, macOS, Magic Trackpad and Safari belong to
Apple.
