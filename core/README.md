# TurnOver Core plugins

## Downloadable trial profiles

These two optional app profiles run when Core reads the matching app. They use accessibility information on your Mac and leave controls that already have names alone. Synthetic replays check the rules. Listening tests in the apps are still needed.

- [QuickTime Playback Position](profiles/quicktime-playback-position) gives an unnamed timeline slider the name “Playback position”. Check that the current time still follows the name. Some QuickTime windows already expose a named slider.
- [Shortcuts Library Navigation](profiles/shortcuts-library-navigation) names the folder sidebar and shortcuts grid. Check that you can still reach the folders and shortcuts inside them. It needs a Core build with support for container labels.

### Try a downloadable profile

1. Press Command Control M to open the TurnOver menu.
2. Choose Plugins.
3. Choose Plugin library.
4. Choose Browse plugins.
5. Choose a plugin to read its description and permissions.
6. Choose Install if you want to try it.

To remove a profile, open Manage installed plugins from Plugins and choose the profile.

The [signed catalogue](library/index.signed.json) identifies the exact downloads. Core checks the signature, expiry, sequence, archive size, file hash, manifest and permissions. The [replay fixtures](replays) use invented examples and are separate from the downloads.

## Bundled profiles

The signed Core app supplies these four profiles for offline installation. Open Plugins, choose Plugin library, then choose the profile directly.

- [JAWS Keys](bundled/jaws-keys) adds JAWS keyboard style for either a laptop or full-size keyboard. Choose Use after installing it to switch styles.
- [My own keys](bundled/my-keys) enables the TurnOver shortcut editor. Your saved shortcuts keep working after you remove the editor.
- [NVDA Keys](bundled/nvda-keys) adds NVDA keyboard style for either a laptop or full-size keyboard. Choose Use after installing it to switch styles.
- [Settings](bundled/settings) moves plugin controls into TurnOver Settings. Removing the profile returns the controls to the Plugins menu and keeps your choices.

## Plugin examples

These folders are for development and local testing. The examples with tests run with `turnover-plugin test <folder>` from a developer build. Running a script in Core requires enabling plugin scripts and approving the script’s permissions.

- [Bambu Studio](examples/bambustudio-profile) labels buttons on the home page and adds shortcuts to create or open a project.
- [Calculator, scripted](examples/sample-script-calculator) gives the Divide and Multiply buttons clearer spoken names and adds a command to read the result.
- [Button chooser, scripted](examples/sample-script-chooser) lists the front window’s buttons and presses the one you choose, where Core allows the action.
- [Sample for TextEdit](examples/sample-textedit) names the window’s document icon and checks the label against a recorded window with example text.

The TextEdit sample uses the [GNU General Public License, version 3 or later](phonon/LICENSE). The other example, bundled and downloadable plugin folders use the [MIT licence](LICENSE).

## Phonon voice helper

The [Phonon voice helper](phonon/README.md) is a standalone Swift program for on-device speech. Its README preserves the earlier developer build and installation instructions. The [helper folder](phonon/helper) requires macOS 15 or later, and the helper downloads its voice model on first use. The source uses the [GNU General Public License, version 3 or later](phonon/LICENSE). The dependency and model have their own licences. The separate Natural Voices companion app for VoiceOver is not available in this catalogue.

The [original TurnOver library](../README.md#original-turnover) has its own submission process.
