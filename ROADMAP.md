# What's coming to TurnOver

TurnOver is in a closed beta. This is what's being worked on and what testers have asked for. What comes next is
decided by TurnOver's developer: requests are weighed, not queued. No dates: things arrive when they're solid. To ask
for something, use Send feedback in the TurnOver menu, or [open a request](../../issues/new/choose) here.

From build 20 TurnOver is a public beta (no key needed) with two modes in one app. **Standard** is what it starts
in: VoiceOver stays on, TurnOver reads a set list of apps and is quiet elsewhere, with almost nothing to set up.
**Experimental**, one menu item away, is the full screen reader testers have had: every setting, any app you give it,
the Windows keyboard style. Most work now goes into Standard: making TurnOver behave exactly as VoiceOver does in
the apps it reads, so that you don't notice it, only its absence.

## Plugins: parked, and why

Plugins (reading rules, keys and labels for an app, made by hand or with an AI) are parked. They are still in the
code, but no longer offered in the menu, the library's hourly checks have stopped, and nothing new is being built
on them for now.

The reason is the one people raised: a screen reader runs with deep access to the Mac, and a way to load other
people's rules into it needs more care than it has had: a reviewed format, a clear line on what a plugin can and
cannot do, signing, and someone other than the developer looking at the result. Nobody had made one yet, so nothing
is lost by waiting. The plugin format, the schemas and the helpers in this repository stay public, and the idea
comes back when it can be done properly.

## Next

- **Gesture control.** The trackpad drives TurnOver: VoiceOver's trackpad gestures in the Mac style, NVDA's touch
  gestures in the Windows style. Flick to move, double tap to activate, the two-finger rotor, read all, exploring by
  touch, and haptics you can feel, as much or as little as you like.
- **Microsoft Outlook, without a plugin.** Up and Down stay in the message list (Outlook's reading pane no longer
  pulls TurnOver away as each message loads).
- **Your VoiceOver scripts, on keys.** AppleScripts written for VoiceOver ("tell application VoiceOver to output")
  run as they are with TurnOver speaking, and each can go on a key, as with VoiceOver's Keyboard Commander.

## Soon

- **A settings window.** Like System Settings: sections down the side, ordinary controls, read by TurnOver itself.
  The TurnOver menu stays as the quick way in.
- **A shortcuts manager.** Every command by category with its keys; add, change or remove keys; clashes with
  VoiceOver's, NVDA's or a plugin's keys pointed out.
- **Voices.** A tidy list (the voices for your languages, best quality first), and changing voice, rate and pitch on
  the fly with VoiceOver's or NVDA's own keys.
- **Sounds one by one.** Each of TurnOver's sounds on or off, or your own; positional sound with an off switch.
- **The rotor in text:** moving by formatting (bold, italic), sentence, line and paragraph.
- **Tables in TextEdit:** NVDA's keys for moving by cell.
- **Finder's icon view:** each item's position ("3 of 12").
- **Safari:** landing on the page where VoiceOver does.

## Later, asked for

- **Word:** arrows inside table cells with several lines.
- **Google Docs, Sheets and Slides:** the Windows style's cursor keys everywhere in them.
- **Image descriptions** on more web pages.
- **Arabic typing** read back in every browser and editor.
- **NVDA's** mouse tracking, progress bar beeps, review modes, setting table headers by hand, maths, annotation
  details and magnifier.
- **VoiceOver's** interactive tutorial, caption and braille panels, and the keypad's last keys.
- **Steam's Windows games** under CrossOver, in TurnOver's Steam support.

## Asked for, suited to plugins one day

- **ChatGPT and Codex:** the apps read cleanly, quick keys both ways.
- **Microsoft Excel:** row and column announcements as you move.
- **iPhone Mirroring.**
- **Music, TV and Podcasts:** more beyond what TurnOver reads now.

## In build 19, out now

- The plugin library; TurnOver works with Steam; Xcode; making plugins with an AI that can try the app; tables in
  TextEdit; NVDA's browse mode keys in full; system dialogs left open are said and easy to reach.
