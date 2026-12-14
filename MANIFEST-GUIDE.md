# Script Mod Manifest Guide (polyglot.mod.json)

This guide covers everything about `polyglot.mod.json` — the manifest file that turns any folder in `mods/` into a Polyglot Loader script mod.

For the full scripting API (commands, events, players, scheduling), see [MODDING-GUIDE-EN.md](MODDING-GUIDE-EN.md).

## Quick start

A script mod is just a folder inside `mods/`:

```
mods/
  my-mod/
    polyglot.mod.json   <- required
    main.js             <- your code
```

Minimal manifest:

```json
{
  "id": "my-mod",
  "name": "My Mod",
  "version": "1.0.0",
  "language": "javascript"
}
```

That's it — restart the server or run `/polyglot reload`, and the mod loads.

## All manifest fields

| Field | Required | Description |
|---|---|---|
| `id` | **yes** | Unique identifier: `a-z`, `0-9`, `-`, `_` only. Becomes the namespace for your items/blocks: `polyglot_<id>:<name>`. **Don't change it after release.** |
| `name` | no | Display name shown in `/polyglot list`. Defaults to `id`. |
| `version` | no | Version string shown in `/polyglot list`. Defaults to blank. |
| `language` | no | One of: `javascript`, `typescript`, `python`, `ruby`, `lua`, `go`, `wasm`. If omitted, the loader detects it from the script file extension. |

## Language auto-detection

If you leave `language` out, the loader picks the language by file extension:

| Extension | Language |
|---|---|
| `.js` | javascript |
| `.ts` | typescript |
| `.py` | python |
| `.rb` | ruby |
| `.lua` | lua |
| `.wasm` | wasm |

So this also works:

```json
{
  "id": "my-mod"
}
```

## Multiple script files

All files with the matching extension in the mod folder are executed, in order:

```
mods/
  my-mod/
    polyglot.mod.json
    main.js
    events.js
    commands.js
```

**Rules:**
- `language` must match the file extensions — don't mix languages in one mod folder.
- Files are executed in alphabetical order; state from earlier files is visible to later ones.

## Packaging as an archive

Instead of a folder, you can ship a `.zip` or `.jar`:

```
my-mod.jar
  polyglot.mod.json    <- must be at the archive root
  main.js
```

The manifest **must be in the root** of the archive, not in a subfolder.

## Optional: resource packs

A mod folder may contain a `resourcepacks/` subdirectory with textures and lang files for custom items/blocks:

```
mods/
  my-mod/
    polyglot.mod.json
    main.js
    resourcepacks/
      my-pack/
        assets/
```

## Encoding rules

- Script files must be **UTF-8**.
- **No BOM.** A UTF-8 BOM breaks the first line of the script (in Python it's a syntax error, in other languages it can corrupt the first statement).

## How the loader loads mods

1. On server start and on `/polyglot reload`, the `mods/` directory is scanned.
2. Folders/archives without `polyglot.mod.json` are silently ignored.
3. Each mod runs in its own isolated context (globals are not shared between mods).
4. On `/polyglot reload`:
   - the script is re-executed over the old state (globals keep old values);
   - event handlers and timers are reset and re-registered — no duplicates;
   - registered items/blocks/commands persist (Minecraft's registry doesn't allow re-registration; `registerItem` returns the existing id).

## Troubleshooting

| Symptom | Cause |
|---|---|
| Nothing in the log about your mod | No `polyglot.mod.json`, or invalid JSON (then look for `[Polyglot] Failed to inspect ...`) |
| `Loading mod ... (N file(s))` but no `evaluated <file>` | Script error — search the log for `[Polyglot] failed to evaluate` |
| `[Polyglot] No runtime for language X` | Language runtime not installed (e.g. GraalVM language packages missing from `mods/`) |

## Complete example

`mods/cookie-clicker/polyglot.mod.json`:

```json
{
  "id": "cookie-clicker",
  "name": "Cookie Clicker",
  "version": "1.0.0",
  "language": "javascript"
}
```

`mods/cookie-clicker/main.js`:

```js
api.registerCommand("cookie", (player) => {
  api.giveItem(player, "minecraft:cookie", 1);
  api.sendMessage(player, "§6Here's your cookie!");
  return 1;
});

api.onPlayerJoin((name) => {
  api.broadcast(`§eWelcome, ${name}! Type /cookie for a treat.`);
});
```
