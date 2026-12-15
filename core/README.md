# Trial plugins for TurnOver Core

These two optional app profiles run when Core reads the matching app. They use accessibility information on your Mac and contain no scripts. They leave controls that already have names alone. Synthetic replays check the rules. Listening tests in the apps are still needed.

## Try a plugin

1. Press Command Control M to open the TurnOver menu.
2. Choose Plugins.
3. Choose Plugin library.
4. Choose Browse plugins.
5. Choose a plugin to read its description and permissions.
6. Choose Install if you want to try it.

To remove it, open Plugins, choose Manage installed plugins, then choose the plugin. Your VoiceOver settings stay in VoiceOver Utility.

## App profiles

- [QuickTime Playback Position](profiles/quicktime-playback-position) gives an unnamed timeline slider the name “Playback position”. Check that the current time still follows the name. Some QuickTime windows already expose a named slider.
- [Shortcuts Library Navigation](profiles/shortcuts-library-navigation) names the folder sidebar and shortcuts grid. Check that you can still reach the folders and shortcuts inside them. It needs a Core build with support for container labels.

The [signed catalogue](library/index.signed.json) identifies the exact downloads. Core checks the signature, expiry, sequence, archive size, file hash, manifest and permissions. The [replay fixtures](replays) use invented examples and are separate from the downloads.

## My own keys

[My own keys](bundled/my-keys) enables the optional TurnOver shortcut editor. Choose it directly in Plugin library. The signed Core app includes a verified copy for offline installation. Removing the editor leaves saved shortcuts in place. The downloaded catalogue cannot replace this reserved plugin.

The original TurnOver library and its submission process remain separate. The profiles here use the [MIT licence](LICENSE).
