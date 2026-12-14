# Гайд: скрипт-моды для Polyglot Loader

Для людей и ИИ-агентов. Polyglot Loader 1.0.0, Minecraft 1.21.11 (Fabric
0.141.6+, loader 0.20.1+). Формат мода и манифест — см.
`SCRIPT-MOD-FORMAT.md`.

## Быстрый старт (проверенный шаблон)

```
mods/hello-py/
  polyglot.mod.json
  main.py
```

polyglot.mod.json:
```json
{"id": "hello-py", "name": "Hello Py", "version": "1.0.0", "language": "python"}
```

main.py:
```python
logger.info("hello-py loaded")

api.registerCommand("hello", lambda args: api.broadcast("Hi! " + args) or 1)
```

Проверка: `/polyglot list` должен показать мод, `/hello world` — broadcast в
чат. Перезагрузка скриптов на живом сервере: `/polyglot reload`.

## Два уровня API

### 1. `api.*` — стабильный высокоуровневый API (рекомендуется)

Не требует knowledge Minecraft-классов, работает одинаково в JS/TS/Python/Lua.
Полный список — в README («ScriptApi»). Ключевое:

- **Контент**: `registerItem(name, options?, handler)`, `registerBlock(name,
  options?)`, `registerRecipe({...})`.
- **События**: `onPlayerJoin`, `onChat`, `onBlockBreak`, `onEntityDeath`,
  `onEntityDamage`, `onAttackBlock`, `onUseBlock`, `onUseItem`,
  `onUseEntity`, `onTick`.
  Хендлеры отмены (`onAttackBlock`/`onUseBlock`/`onUseItem`/`onUseEntity`/
  `onEntityDamage`) возвращают `true` для отмены действия.
- **Игроки**: `sendMessage`, `broadcast`, `sendTitle`, `sendActionBar`,
  `playSound`, `spawnParticle`, `setHealth/getHealth`, `setFood`, `giveItem`,
  `teleport`, `applyEffect`, `strikeLightning`, `ignite`, `spawnMob`,
  `setGameMode`, `addExperience`, `damage`, `setBlock`, `getPosition`,
  `onlinePlayers`, `execute("cmd")`.
- **Состояние и таймеры**: `storeData/getData` (KV на время работы сервера),
  `schedule(ticks, fn)`, `scheduleRepeat(delay, interval, fn)`,
  `registerCommand(name, fn(args)->int)`.
- **Метаданные**: `api.modId()`, `api.logger()` (= глобальный `logger`).

### 2. `mc.*` — мост к Java-классам Minecraft (yarn-имена)

Если `api.*` не покрывает задачу, есть прямой доступ к серверу через yarn
названия (как в исходниках Minecraft):

```python
server = mc.server()            # MinecraftServer или None до старта сервера
p = mc.player("Steve")          # ServerPlayerEntity или None
w = mc.world("overworld")       # overworld | nether | end
st = mc.stack("minecraft:diamond", 3)   # ItemStack
t = mc.text("hello")            # Text.literal
bp = mc.pos(1.5, 64, -3.5)      # BlockPos.ofFloored
v = mc.vec(0, 1, 0)             # Vec3d
item = mc.item("minecraft:emerald")     # Item из реестра
```

Низкоуровневые вызовы (без прокси):
```python
obj = mc.newObject("net.minecraft.item.ItemStack", mc.item("minecraft:diamond"), 3)
mc.call(obj, "getCount")            # вызывает метод, возвращает результат
mc.callStatic("net.minecraft.text.Text", "literal", "hi")
mc.get(obj, "count"); mc.getStatic("net.minecraft.util.UseAction", "NONE")
mc.set(obj, "count", 5)
r = mc.tryCall(obj, "someMethod")   # вернёт "ERR: ..." вместо исключения
```

### 3. `mc.wrap()` / `mc.wrapClass()` — натуральный синтаксис (PolyProxy)

`mc.wrap(javaObject)` возвращает прокси, у которого **методы вызываются
напрямую с yarn-именами**, а поля/методы с intermediary-именами транслируются
автоматически:

```python
Text = mc.wrapClass("net.minecraft.text.Text")     # класс-прокси
t = Text.literal("hi")                              # статический метод
BlockPos = mc.wrapClass("net.minecraft.util.math.BlockPos")
p = BlockPos.new(7, 8, 9)                           # конструктор (Klass.new)

st = mc.wrap(mc.stack("minecraft:diamond", 3))
st.getCount()               # yarn-имя метода
st.proxy("getMaxCount")     # явный вызов метода как executable
```

Правила PolyProxy (проверено на GraalVM 25):
- `obj.method(args)` — обычный вызов (yarn или runtime-имя);
- `Klass.new(args)` — конструктор; `Klass.method(args)` — статический метод;
  `Klass.CONSTANT` — enum-константа/статическое поле;
- `obj.proxy("methodName")` — вернёт executable-член для передачи как коллбек;
- `obj.unwrap()` — исходный Java-объект (для передачи в api-методы);
- в Python ловите только `except Exception` — `Throwable` в GraalPy нет.

### 4. Интроспекция

```python
mc.methods(obj)      # имена методов (yarn-имена вместо intermediary)
mc.fields(obj)       # имена полей
mc.classNameOf(obj)  # yarn-имя класса объекта, напр. net.minecraft...ServerPlayerEntity
mc.enums("net.minecraft.item.consume.UseAction")  # константы enum-класса
mc.diag()            # диагностика маппингов
```

### 5. Таймеры моста

```python
TOKEN = mc.every(1, 20, task_fn)   # delay=1 тик, интервал=20 тиков
...
mc.cancel(TOKEN)                   # остановить
```

Задачи `mc.every` автоматически отменяются при `/polyglot reload` и выгрузке
мода — на reload скрипт создаёт их заново.

## Критический паттерн: доступ к серверу при загрузке

Моды вычисляются ДО `SERVER_STARTED`, поэтому `mc.server()` во время
загрузки = `None` (null). НИКОГДА не обращайтесь к серверу на верхнем уровне
скрипта. Шаблон ожидания:

```python
def wait_server():
    if mc.server() is None:
        return
    # здесь сервер уже доступен: mc.player(...), mc.world(...)
    mc.cancel(TOKEN)          # обязательная отмена!

TOKEN = mc.every(1, 20, wait_server)
```

В JavaScript: `var TOKEN = mc.every(1, 20, function () { ... mc.cancel(TOKEN); });`
(объявите `var TOKEN` заранее, если нужны ссылки внутри).

Для чистых `api.*`-модов это не нужно: `api.onTick`, `api.schedule`,
`api.registerCommand` и события срабатывают только при живом сервере.

## Примеры-рецепты

### Защита территории (отмена действий)
```js
var CLAIMED = { "0 64 0": "Steve" };
api.onUseBlock(function (player, pos, blockId) {
  if (CLAIMED[pos] && CLAIMED[pos] !== player) {
    api.sendMessage(player, "§cЧастная территория");
    return true;   // отменить ПКМ
  }
  return false;
});
```

### Кастомный предмет
```js
api.registerItem("magic_wand", { lore: ["§5Волшебная палочка"], glint: true },
  function (playerName) {
    api.spawnParticle("minecraft:heart", 0, 80, 0, 10, 1, 1, 1, 0.1);
    api.playSound(playerName, "minecraft:entity.player.levelup", 1, 1);
    return 1;   // SUCCESS; 0 = PASS
  });
```

### Playerstats (таймер + команда + KV)
```python
INTERVAL = 100
def report():
    names = api.onlinePlayers()
    if names:
        api.broadcast("Онлайн: " + names)
TOKEN = mc.every(1, INTERVAL, report)

api.registerCommand("stats", lambda args: api.sendMessage(args or "console", "ticks: %d" % api.getExperienceLevel("Steve") if args else 1) or 1)
```

## Гайд для ИИ-агентов (особенности и грабли)

1. **Манифест обязателен.** Без `polyglot.mod.json` мод молча не грузится.
2. **UTF-8 без BOM.** BOM в `.py` = SyntaxError на первой строке.
3. **GraalPy**: нет `Throwable`; ловите `except Exception`. Хост-Java
   исключения могут прилетать как RuntimeError — оборачивайте рискованные
   вызовы в `try/except Exception`.
4. **`mc.server()` = None при загрузке** — см. паттерн `mc.every` выше.
5. **Reload**: глобальные переменные скрипта сохраняются (контекст
   переиспользуется) — инициализация вида `COUNT = 0` НЕ сбросит счётчик;
   используйте `api.storeData/getData` для состояния, которое должно
   сбрасываться детерминированно, или закладывайте версию в ключ.
6. **`UseAction`** в 1.21.11: `net.minecraft.item.consume.UseAction` (не
   `net.minecraft.util.UseAction`).
7. **Отмена событий**: хендлеры `on*`-отмены возвращают `true` для отмены.
   В Python возвращайте `True`, в JS — `true`; `None`/`undefined`/`0` — не
   отменяют.
8. **registerCommand handler** возвращает int (0 = провал brigadier).
9. **Тики**: 20 тиков = 1 секунда. `onTick` — каждый тик, тяжёлая логика
   через `mc.every`/`scheduleRepeat`.
10. **Переводы/текстуры кастомного контента**: авто-генерируются только
    модели/блокстейты; текстуры PNG кладите в
    `resourcepacks/polyglot_<modid>/assets/polyglot_<modid>/textures/item/`
    (или `block/`). В 1.21.4+ нужны также `items/*.json` определения —
    для кастомных предметов с не-ванильными текстурами.
11. **Идентификаторы**: `id` мода и имена предметов/блоков — `[a-z0-9_-]`.
12. **Не блокируйте серверный поток**: без `time.sleep`, бесконечных циклов
    с ожиданием — только `mc.every`/`api.schedule`.
13. **Сообщение об ошибках в логе**: `[Polyglot] <что> failed: <исключение>`,
    ваш `logger.info/warn/error` пишется с префиксом `polyglot/<modid>`.
14. **Порядок загрузки файлов** мода алфавитный; общие константы между
    файлами не шарятся (каждый файл — отдельный eval поверх того же
    контекста: определённый в main.py `X` виден в utils.py только если
    utils.py исполняется ПОСЛЕ).

## Чеклист готовности мода (для ИИ)

- [ ] `polyglot.mod.json` с уникальным `id`, UTF-8 без BOM
- [ ] Скрипт исполняется без ошибок: в логе есть `evaluated <file>`
- [ ] Нет обращений к `mc.server()`/`mc.player()` на верхнем уровне
- [ ] Таймеры `mc.every` отменяются (`mc.cancel`) или переживают reload
- [ ] `/polyglot list` показывает мод, команды работают
- [ ] `/polyglot reload` не создаёт дублей событий (проверить лог)
