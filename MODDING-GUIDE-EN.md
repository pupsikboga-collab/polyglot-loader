# Polyglot Loader Modding Guide (EN)

The complete guide to writing script mods for Polyglot Loader 1.0.0.
Minecraft 1.21.11, Fabric Loader 0.20.1+, Fabric API 0.141.6+.

This guide is written for humans and AI agents. Related documents:

- `SCRIPT-MOD-FORMAT.md` — mod format and manifest (short spec);
- `MODDING-GUIDE-RU.md` — Russian version of this document.

Everything described here has been verified on a live dedicated 1.21.11
server (GraalVM Polyglot 25): examples, timings, error behavior, reload.

## Contents

1. [How it works](#1-how-it-works)
2. [First mod in 5 minutes](#2-first-mod-in-5-minutes)
3. [The polyglot.mod.json manifest](#3-the-polyglotmodjson-manifest)
4. [The api.* layer](#4-the-api-layer)
5. [The mc.* bridge: Java class access](#5-the-mc-bridge-java-class-access)
6. [PolyProxy: natural syntax](#6-polyproxy-natural-syntax)
7. [Introspection](#7-introspection)
8. [Timers and scheduling](#8-timers-and-scheduling)
9. [Accessing the server during load](#9-accessing-the-server-during-load)
10. [Custom content and resources](#10-custom-content-and-resources)
11. [Debugging and diagnostics](#11-debugging-and-diagnostics)
12. [Error isolation](#12-error-isolation)
13. [Reload and state](#13-reload-and-state)
14. [Known pitfalls](#14-known-pitfalls)
15. [FAQ](#15-faq)
16. [Mod readiness checklist](#16-mod-readiness-checklist)

---

## 1. How it works

A script mod is a folder (or zip/jar archive) inside the server's `mods/`
containing a `polyglot.mod.json` manifest and sources in a scripting
language. No Java compilation needed: the `polyglot-loader` host mod finds
the manifest, detects the language, and runs your script inside the server
via GraalVM Polyglot (GraalPy / GraalJS / GraalWasm / LuaJ).

Key properties:

- every mod runs in its own context: globals of one mod are invisible to
  others, and an error in one mod never crashes the server (see
  [error isolation](#12-error-isolation));
- scripts run on the server main thread — events and timers are enough for
  almost any logic; `time.sleep` and busy-wait loops are forbidden;
- live reload without a restart: `/polyglot reload` rescans `mods/`.

Supported languages: Python, JavaScript, TypeScript, Ruby, Lua, Go
(GraalWasm), WebAssembly. Scripts are UTF-8, **no BOM**.

## 2. First mod in 5 minutes

Layout:

```
mods/hello-py/
  polyglot.mod.json
  main.py
```

`polyglot.mod.json`:

```json
{"id": "hello-py", "name": "Hello Py", "version": "1.0.0", "language": "python"}
```

`main.py`:

```python
logger.info("hello-py loaded")

api.registerCommand("hello", lambda args: api.broadcast("Hi! " + args) or 1)
```

Verification:

1. Start the server (or run `/polyglot reload` on a live one).
2. `/polyglot list` should show `hello-py v1.0.0 (python, 1 file(s))`.
3. The log contains `[Polyglot] Loading mod hello-py ...` and `evaluated main.py`.
4. `/hello world` broadcasts to chat.

## 3. The polyglot.mod.json manifest

```json
{
  "id": "my-mod",
  "name": "My Mod",
  "version": "1.0.0",
  "language": "javascript"
}
```

| Field | Required | Description |
|---|---|---|
| `id` | yes | `[a-z0-9_-]`. Part of content ids: `polyglot_<id>:<name>` |
| `name` | no | Display name (defaults to `id`) |
| `version` | no | Version shown in `/polyglot list` |
| `language` | no | `javascript`, `typescript`, `python`, `ruby`, `lua`, `go`, `wasm`. If omitted — detected from file extensions |

Rules:

- a mod without a manifest is **silently** skipped; invalid JSON means the
  mod is skipped with `[Polyglot] Failed to inspect ...` (see
  [debugging](#11-debugging-and-diagnostics));
- every file with a matching extension inside the mod folder is executed in
  order (alphabetical); `main.py`/`main.js` is the conventional entry point;
- `id` is part of the content namespace — do not change it after release;
- script files are UTF-8 without BOM (a BOM in `.py` = SyntaxError on the
  first line).

## 4. The api.* layer

The stable high-level API. No knowledge of Minecraft Java classes needed;
identical across all languages.

### Content

- `registerItem(name, options?, handler)` — custom item; returns the final
  id (`polyglot_<modid>:<name>`); `handler(playerName)` is called on use and
  returns `1` (SUCCESS) or `0` (PASS); `options`:
  `{ lore: [...], glint: true, ... }`;
- `registerBlock(name, options?)` — custom block;
- `registerRecipe({...})` — recipe.

### Events

`onPlayerJoin`, `onChat`, `onBlockBreak`, `onEntityDeath`, `onEntityDamage`,
`onAttackBlock`, `onUseBlock`, `onUseItem`, `onUseEntity`, `onTick`.

Canceling handlers (`onAttackBlock`/`onUseBlock`/`onUseItem`/`onUseEntity`/
`onEntityDamage`) return `true` to cancel the action, `false`/`None`/
`undefined` to let it through. `onTick` fires every server tick (20/s);
put heavy logic in timers, not in `onTick`.

### Players and world

`sendMessage`, `broadcast`, `sendTitle`, `sendActionBar`, `playSound`,
`spawnParticle`, `setHealth/getHealth`, `setFood`, `giveItem`, `teleport`,
`applyEffect`, `strikeLightning`, `ignite`, `spawnMob`, `setGameMode`,
`addExperience`, `damage`, `setBlock`, `getPosition`, `onlinePlayers`,
`execute("cmd")`.

Notes:

- `api.broadcast` writes **to chat only** — it is not mirrored to the server
  console (use `logger.info` for console output);
- `api.execute("cmd")` runs a command as the server.

### State and timers

- `api.storeData(key, value)` / `api.getData(key, default)` — a KV store
  for the server's lifetime; survives reload (unlike script globals, see
  [reload](#13-reload-and-state));
- `api.schedule(ticks, fn)` — one-shot task after N ticks;
- `api.scheduleRepeat(delay, interval, fn)` — repeating task;
- `api.registerCommand(name, fn(args) -> int)` — server command; the
  handler returns an int (0 = brigadier failure).

### Metadata

- `api.modId()` — this mod's id;
- `api.logger()` — same as the global `logger`; log lines carry the
  `polyglot/<modid>` prefix.

## 5. The mc.* bridge: Java class access

If `api.*` does not cover your task, there is direct server access using
yarn names (as in Minecraft sources).

Constructor helpers:

```python
server = mc.server()            # MinecraftServer or None before server start
p = mc.player("Steve")          # ServerPlayerEntity or None
w = mc.world("overworld")       # overworld | nether | end
st = mc.stack("minecraft:diamond", 3)   # ItemStack
t = mc.text("hello")            # Text.literal
bp = mc.pos(1.5, 64, -3.5)      # BlockPos.ofFloored
v = mc.vec(0, 1, 0)             # Vec3d
item = mc.item("minecraft:emerald")     # Item from the registry
```

Low-level calls (no proxy):

```python
obj = mc.newObject("net.minecraft.item.ItemStack", mc.item("minecraft:diamond"), 3)
mc.call(obj, "getCount")            # invokes the method, returns the result
mc.callStatic("net.minecraft.text.Text", "literal", "hi")
mc.get(obj, "count")
mc.getStatic("net.minecraft.item.consume.UseAction", "NONE")
mc.set(obj, "count", 5)
r = mc.tryCall(obj, "someMethod")   # returns "ERR: ..." instead of throwing
```

## 6. PolyProxy: natural syntax

`mc.wrap(javaObject)` returns a proxy whose methods are called directly by
yarn names; intermediary names are translated automatically.

```python
Text = mc.wrapClass("net.minecraft.text.Text")     # class proxy
t = Text.literal("hi")                              # static method
BlockPos = mc.wrapClass("net.minecraft.util.math.BlockPos")
p = BlockPos.new(7, 8, 9)                           # constructor

st = mc.wrap(mc.stack("minecraft:diamond", 3))
st.getCount()               # yarn method name
st.proxy("getMaxCount")     # explicit call as an executable member
st.unwrap()                 # the original Java object (for api.* calls)
```

PolyProxy rules (verified on GraalVM 25):

- `obj.method(args)` — a regular call (yarn or runtime name);
- `Klass.new(args)` — constructor; `Klass.method(args)` — static method;
  `Klass.CONSTANT` — enum constant / static field;
- `obj.proxy("methodName")` — the executable member (to pass as a callback);
- `obj.unwrap()` — the original Java object;
- in Python you can only catch `except Exception` — there is no `Throwable`
  type in GraalPy.

## 7. Introspection

```python
mc.methods(obj)      # method names (yarn names instead of intermediary)
mc.fields(obj)       # field names
mc.classNameOf(obj)  # yarn class name, e.g. ...ServerPlayerEntity
mc.enums("net.minecraft.item.consume.UseAction")  # constants of an enum class
mc.diag()            # mapping diagnostics
```

## 8. Timers and scheduling

The main tool for background logic is `mc.every`. The signature takes
**exactly three arguments**:

```python
TOKEN = mc.every(delayTicks, intervalTicks, handler)
# delayTicks    — ticks until the first firing
# intervalTicks — interval between firings (in ticks)
# handler       — a zero-argument function

TOKEN = mc.every(1, 40, tick40)   # first firing after 1 tick, then every 2 s
mc.cancel(TOKEN)                  # stop it
```

Measured on a live server: `interval=40` → 30 firings per 60 s;
`interval=100` → 12 firings per 60 s (20 ticks = 1 second).

Properties and rules:

- the handler runs on the server main thread;
- **errors do not kill the timer**: an exception in the handler is caught
  and logged as `[mc.every] task failed: <exception>` (WARN) on every
  failed firing; the timer keeps running. Handy as a "pulse" for debugging
  timing, but fix the error — the log grows on every firing;
- all `mc.every` tasks of a mod are automatically canceled on
  `/polyglot reload` and on mod unload — the script re-creates them on
  reload (no duplicates);
- `api.schedule` / `api.scheduleRepeat` are the stable-API equivalents.

### Timers freeze when the server pauses

All timers count **server ticks**. On a dedicated server with
`pause-when-empty-seconds > 0` (in `server.properties`) ticks stop when no
players are online — timers do not fire until somebody joins. For example,
a 100-tick timer "lags behind" by the whole pause duration.

- This is standard Minecraft behavior, not a loader bug.
- On test servers where timers must run continuously, set
  `pause-when-empty-seconds=0` in `server.properties`.
- In gameplay this is usually what you want: the world freezing while empty
  also honestly pauses your tasks.

## 9. Accessing the server during load

Mods are evaluated **before** `SERVER_STARTED`, so `mc.server()` during
loading = `None` (null). NEVER touch the server at the top level of a
script — only inside commands, events, and timers.

The wait-for-server pattern:

```python
def wait_server():
    if mc.server() is None:
        return
    # the server is available here: mc.player(...), mc.world(...)
    mc.cancel(TOKEN)          # mandatory cancel!

TOKEN = mc.every(1, 20, wait_server)
```

In JavaScript:

```js
var TOKEN = mc.every(1, 20, function () {
  if (mc.server() === null) return;
  // ...
  mc.cancel(TOKEN);
});
```

Pure `api.*` mods do not need this: `api.onTick`, `api.schedule`,
`api.registerCommand`, and events only fire while the server is live.

## 10. Custom content and resources

- Identifiers: the mod `id` and item/block names are `[a-z0-9_-]`.
- Models/blockstates and placeholder textures are auto-generated: a custom
  item is visible in game right away, even without your files.
- Put your own textures/translations into the mod's resource pack:

```
my-mod/resourcepacks/polyglot_<modid>/assets/polyglot_<modid>/
  textures/item/<name>.png     (or textures/block/)
  lang/en_us.json, lang/ru_ru.json
  models/item/<name>.json
```

- On 1.21.4+, items with non-vanilla textures additionally need
  definitions in `assets/polyglot_<modid>/items/<name>.json`.
- For a complete example see `examples/chaos-items` in the release package.

## 11. Debugging and diagnostics

### Commands

- `/polyglot list` — which mods are loaded (id, version, language, file count);
- `/polyglot reload` — rescan `mods/` without a restart; responds with
  `[Polyglot] reloaded, N mod(s) loaded (was M)`.

### What to look for in the log (`logs/latest.log`)

| What you see | What it means |
|---|---|
| `[Polyglot] Loading mod <id> ... (N file(s))` | the mod was found and is loading |
| `evaluated <file>` | the script executed without errors |
| `[Polyglot] failed to evaluate` + stack trace | a script execution error: the mod is broken, the server is fine |
| `[Polyglot] Failed to inspect <path>: ...MalformedJsonException` | invalid manifest JSON: the mod is skipped, the server is fine |
| `[mc.every] task failed: <exception>` | an exception inside a timer handler: the timer keeps firing |
| `[Polyglot] No runtime for language X` | the language runtime is not installed (no GraalVM runtime in the loader) |
| `polyglot/<modid>` | your `logger.*` output |

### Techniques

- Simplest timer pulse: temporarily throw inside the handler and count
  `[mc.every] task failed` lines — this is how real timer bugs were caught
  before release.
- `logger.info(api.modId(), ...)` — identify which mod wrote a line.
- Low-level Java bridge debugging: `mc.diag()`, `mc.classNameOf(obj)`,
  `mc.methods(obj)`.
- `mc.tryCall(obj, "method")` instead of `mc.call` — returns `"ERR: ..."`
  instead of throwing, convenient in REPL style.

## 12. Error isolation

Every mod runs in its own GraalVM context. Verified on a live server: none
of these vectors crashes the server or affects other mods.

| Vector | What happens |
|---|---|
| SyntaxError in `.py` | the mod does not execute (`failed to evaluate`), server fine |
| ReferenceError during `.js` execution | same: the mod is skipped, others keep working |
| Invalid JSON in `polyglot.mod.json` | `[Polyglot] Failed to inspect ...`, mod silently skipped |
| `throw` inside an `mc.every` handler | WARN `[mc.every] task failed` on every firing, timer alive, server fine |

Bottom line: a broken script mod cannot crash the server or break sibling
mods. But the mod stays "silent" — check the log to learn why.

## 13. Reload and state

On `/polyglot reload`:

- the mod context is **reused** and the script runs again on top of the old
  state: global variables keep their previous values. Initialization like
  `COUNT = 0` will NOT reset a counter. Deterministic state belongs in
  `api.storeData/getData` (or version your keys);
- the mod's event slots and timers are reset and re-registered — no
  duplicate handlers;
- the mod's `mc.every` tasks are canceled and re-created by the script;
- items/blocks/commands cannot be re-registered (the Minecraft registry
  forbids it): `registerItem` returns the previous id.

## 14. Known pitfalls

1. **The manifest is mandatory.** Without `polyglot.mod.json` the mod is
   silently skipped.
2. **UTF-8 without BOM.** A BOM in `.py` = SyntaxError on the first line.
3. **GraalPy**: there is no `Throwable`; catch `except Exception`. Host-Java
   exceptions may surface as RuntimeError — wrap risky calls in
   `try/except Exception`.
4. **`mc.server()` = None during load** — see section 9.
5. **Reload preserves script globals** — see section 13.
6. **`mc.every` takes 3 arguments**: `every(delayTicks, intervalTicks,
   handler)`. A two-argument call is an arity error.
7. **Timers freeze during a server pause** (`pause-when-empty-seconds`) —
   see section 8.
8. **`UseAction`** in 1.21.11: `net.minecraft.item.consume.UseAction` (not
   `net.minecraft.util.UseAction`).
9. **Event cancellation**: canceling `on*` handlers return `true` to cancel.
   In Python return `True`, in JS — `true`; `None`/`undefined`/`0` do not
   cancel.
10. **`registerCommand` handler** returns an int (0 = brigadier failure).
11. **Ticks**: 20 ticks = 1 second. `onTick` fires every tick; heavy logic
    belongs in `mc.every`/`scheduleRepeat`.
12. **Textures**: models/blockstates and placeholders are auto-generated;
    your PNGs go into
    `resourcepacks/polyglot_<modid>/assets/polyglot_<modid>/textures/item/`
    (or `block/`); on 1.21.4+ also add `items/*.json` (section 10).
13. **Identifiers**: `[a-z0-9_-]` for the mod id and content names.
14. **Do not block the server thread**: no `time.sleep`, no busy-wait loops —
    only timers and events.
15. **Mod files load in alphabetical order**; shared constants are not
    shared between files: each file is a separate eval on top of the same
    context; `X` from `main.py` is visible in `utils.py` only if
    `utils.py` executes AFTER.
16. **`api.broadcast`** writes to chat only, not the console.
17. **Log format**: `[Polyglot] <what> failed: <exception>`; your `logger.*`
    lines carry the `polyglot/<modid>` prefix.

## 15. FAQ

**My timer fires half as often as it should. Why?**
Most likely the server is paused (`pause-when-empty-seconds > 0`, no
players online) — ticks stop and the interval "stretches". Check
`server.properties` or join the server.

**An `mc.every` task fires every tick. Is that a bug?**
Check the signature: `mc.every(delayTicks, intervalTicks, handler)` — three
arguments. A two-argument call will not give you the intended interval.

**The mod does not show up in `/polyglot list`.**
Three typical causes: no `polyglot.mod.json`; invalid JSON (look for
`Failed to inspect` in the log); the script threw during execution (look
for `failed to evaluate`).

**A variable resets on reload, but the counter keeps growing.**
The context is reused: `COUNT = 0` on re-execution does not help if a
timer from the previous run is still alive — it keeps writing to `COUNT`.
After reload timers are re-created by the script, but global values are
old. Use `api.storeData/getData`.

**How do I get an item by name?**
`mc.item("polyglot_<modid>:<name>")` — an Item from the registry, then
`mc.stack(...)` / `api.giveItem(...)`.

**How do I run a command as the server?**
`api.execute("say hi")`. As a player — via `mc.*` and `ServerPlayerEntity`
(sections 5–6).

**Why is my broadcast invisible in the console?**
By design: `api.broadcast` is chat only. For the console use `logger.info`.

## 16. Mod readiness checklist

- [ ] `polyglot.mod.json` with a unique `id`, UTF-8 without BOM
- [ ] The script executes without errors: `evaluated <file>` is in the log
- [ ] No `mc.server()`/`mc.player()` calls at the top level
- [ ] Every `mc.every` call uses three arguments
- [ ] `mc.every` timers are canceled (`mc.cancel`) or survive reload without duplicates
- [ ] Canceling event handlers return `true` to cancel
- [ ] `/polyglot list` shows the mod, commands work
- [ ] `/polyglot reload` creates no duplicate handlers (check the log)
- [ ] Pause behavior: you know how your timers behave on an empty server
