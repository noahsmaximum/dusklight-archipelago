## Install

1. **Mod** — put `archipelago.dusk` in your Dusklight mods folder:
   - Windows: `%APPDATA%\TwilitRealm\Dusklight\mods`
   - Linux: `~/.local/share/TwilitRealm/Dusklight/mods`
   - macOS: `~/Library/Application Support/TwilitRealm/Dusklight/mods`
2. **Apworld** — put `tp_dusklight.apworld` in your Archipelago `custom_worlds` folder.
3. **YAML** — grab a preset below, or generate a template from the Archipelago Launcher. Set `name:` to your slot name.

Then in Dusklight: use the arrows on the Play button to pick **Archipelago**, start a **new file**, and enter your server address, slot name and password. The seed builds from the server and you play.

Needs Dusklight 2.0.1 or newer. This mod carries its own copy of the randomizer, so Dusklight's built-in Randomizer doesn't need updating or removing; the two don't interfere.

## What's new in 1.9.1

A mod-only fix release. Keep apworld 1.9.1; multiworlds already running just need the new `archipelago.dusk`.

- **Gale Boomerang is granted again** (#10). Beating Ook when the check still holds the Gale Boomerang itself (always the case in an unshuffled Forest Temple) played the catch but never gave the item.
- **Starting Form: Wolf now starts you as a wolf.** The setting only changed logic before; Link always started human. Return to Spawn keeps a wolf start a wolf until the Shadow Crystal is found. Needs a new save.

See [1.9.0](https://github.com/noahsmaximum/dusklight-archipelago/releases/tag/v1.9.0) for the Covers tab, tracker strike-outs, gray filler boxes and the rest.

## Updating

Update the mod and the apworld **together**. The generating host needs the new apworld for the new presets and options; if the logic data ever differs between a player's mod and the seed, the mod refuses it and says to update. Finish any multiworld already in progress on the versions you started it with.
