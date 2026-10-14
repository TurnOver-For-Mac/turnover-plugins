# Adding a plugin to the library

Anyone can. Nobody has to approve it by hand: if it passes the checks, it goes in.

## 1. Make it

Make the plugin on your own Mac first (GUIDE.md): by pointing in TurnOver, by hand, or with an AI from the TurnOver
menu, Plugins. Install it from its folder and use it. Nothing here is needed for that, and nothing stops you sharing
the folder with friends directly.

## 2. Check it

```
/Applications/TurnOver.app/Contents/MacOS/turnover-plugin check "<your plugin folder>" --listing
```

"ready to list" means it will pass. Every PROBLEM line says what to change.

## 3. Send it

Open a pull request that adds one folder, `plugins/<your plugin's id>/`, holding `manifest.json`, `profile.json` and,
if you like, `tests/`. Then:

1. **Within a minute**, a check on the pull request applies the library's rules (below) and says in plain words if
   anything is wrong.
2. **Within the hour**, TurnOver runs its full plugin check, the same one as step 2. If it passes, your plugin is
   merged and is in everyone's Plugin library at the Community level, with your GitHub name as its maker. If not,
   you get a comment saying what to change; push a fix to the same pull request and it is checked again.

## The rules

- **One plugin per pull request**, and only its own folder: nothing else in the repository.
- **Only plugin files**: manifest.json, profile.json, tests/<name>.json; each at most 1 MB.
- **The folder is the id**: the manifest's id is the folder's name.
- **One plugin per app.** If an app already has one, improve that plugin: ask its maker, or open an issue.
- **You look after what you add.** Only you can update your plugin. If you stop, someone can ask to take it over.
- **Never anything private.** Test screens recorded with `--no-mask` keep the app's text: only share screens that
  hold nothing personal.

## Levels

- **Community**: passed every automatic check. Most plugins.
- **Verified**: reviewed by a person as well. Needed for renaming things the app already names.
- **Official**: made by TurnOver.

## Something wrong with a plugin?

Open an issue. A plugin that does harm is withdrawn: it leaves the library, and TurnOver moves installed copies aside
within a day.
