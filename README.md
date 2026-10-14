# TurnOver plugins

Plugins for [TurnOver](https://doll-eye.github.io/turnover-updates/), the screen reader for the Mac. These are
the plugins in TurnOver's plugin library (TurnOver menu, Plugins, Plugin library), in full, so anyone can read
exactly what each one does before installing it.

What's coming to TurnOver, and what's been asked for: [ROADMAP.md](ROADMAP.md).

## What a plugin is

A folder with two plain text files:

- `manifest.json`: its name, the apps it works in, what it can do, who made it, and what it reads.
- `profile.json`: its rules. Names for unlabelled controls, keys, things to read when they change, and things
  to keep quiet.

A plugin can't run code, read or write files, use the network or touch any app it doesn't name. TurnOver
checks every plugin when it loads and again when it installs, and says in words what each key does before you
agree to it. The full list is in [GUIDE.md](GUIDE.md), "What a plugin can and cannot do".

## The plugins

| Plugin | For | What it does |
|---|---|---|
| [Steam speech](plugins/steam-speech) | Steam | Big Picture and Steam's Electron games speak. Its program is open too: [helpers/steam-speech](helpers/steam-speech). |
| [Xcode](plugins/xcode) | Xcode | Says build and test results as they happen; keys to build, run, test and hear the status. |
| [Calculator](plugins/calculator) | Calculator | An example of every kind of key: read, press, choose a menu item, send a key. |
| [Bambu Studio](plugins/bambustudio-profile) | Bambu Studio | An example: names the home page's buttons, keys for a new or existing project. |

Steam speech is the one plugin with a program of its own. Its source is in [helpers/steam-speech](helpers/steam-speech),
and TurnOver builds it from there; only TurnOver's own plugins may have one.

## Examples to learn from

- **Calculator**: each kind of key, with a comment saying what each line does.
- **Xcode**: watching for news (build results), reading a status, pressing a button, choosing menu items.
- **Bambu Studio**: naming unlabelled buttons from the text beside them.

## Plugins come from you; TurnOver supplies the parts

TurnOver's core handles each kind of app once: how apps built with Apple's kits, Electron, Chromium, Catalyst or
wxWidgets behave. Plugins do the rest for one app at a time. With the app in front, open the TurnOver menu,
Plugins, Plugin library, and choose "No plugin for this app yet". TurnOver finds what the app is built with, then:

- **TurnOver has the parts:** make the plugin yourself (by hand or with an AI, from the same menu), or
  [post it as wanted](../../issues/new?template=plugin-wanted.yml) for plugin makers to pick up.
- **TurnOver hasn't got the parts yet** (Java, Qt, Flutter, .NET, Unity, or an app that tells the Mac almost
  nothing): [ask for the parts](../../issues/new?template=parts-request.yml), or by email from the same menu.

## The library's own files

- `levels.json`: each plugin's level. Community (passed every automatic check), Verified (reviewed by a person)
  or Official (made by TurnOver).
- `authors.json`: who each plugin is from, as the library says it.
- `withdrawn.txt`: plugins taken out of the library. TurnOver moves an installed copy aside.
- `schema/`: JSON schemas for both files, for editors and AIs.

The library's list is built from this folder and signed by TurnOver; TurnOver refuses a list or a download that
doesn't match its signature.

## Making one

Read [GUIDE.md](GUIDE.md), then [CONTRIBUTING.md](CONTRIBUTING.md) to add it to the library. You can make a plugin by pointing in TurnOver (TurnOver Shift Slash), by hand, or with an
AI (TurnOver menu, Plugins).

## Licence

MIT, for every plugin here unless its manifest says otherwise. TurnOver itself is not open source.
