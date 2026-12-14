# Моддинг-гайд Polyglot Loader (RU)

Полное руководство по написанию скрипт-модов для Polyglot Loader 1.0.0.
Minecraft 1.21.11, Fabric Loader 0.20.1+, Fabric API 0.141.6+.

Гайд для людей и ИИ-агентов. Соседние документы:

- `SCRIPT-MOD-FORMAT.md` — формат мода и манифеста (краткая спецификация);
- `MODDING-GUIDE-EN.md` — английская версия этого документа.

Всё, что здесь описано, проверено на живом выделенном сервере 1.21.11
(GraalVM Polyglot 25): примеры, тайминги, поведение при ошибках и reload.

## Содержание

1. [Как это работает](#1-как-это-работает)
2. [Первый мод за 5 минут](#2-первый-мод-за-5-минут)
3. [Манифест polyglot.mod.json](#3-манифест-polyglotmodjson)
4. [API уровня api.*](#4-api-уровня-api)
5. [Мост mc.*: доступ к Java-классам](#5-мост-mc-доступ-к-java-классам)
6. [PolyProxy: натуральный синтаксис](#6-polyproxy-натуральный-синтаксис)
7. [Интроспекция](#7-интроспекция)
8. [Таймеры и планирование](#8-таймеры-и-планирование)
9. [Доступ к серверу при загрузке](#9-доступ-к-серверу-при-загрузке)
10. [Кастомный контент и ресурсы](#10-кастомный-контент-и-ресурсы)
11. [Отладка и диагностика](#11-отладка-и-диагностика)
12. [Изоляция ошибок](#12-изоляция-ошибок)
13. [Reload и состояние](#13-reload-и-состояние)
14. [Известные грабли](#14-известные-грабли)
15. [FAQ](#15-faq)
16. [Чеклист готовности мода](#16-чеклист-готовности-мода)

---

## 1. Как это работает

Скрипт-мод — это папка (или zip/jar-архив) в `mods/` сервера, внутри которой
лежит манифест `polyglot.mod.json` и исходники на скриптовом языке.
Компиляция Java не нужна: хост-мод `polyglot-loader` находит манифест,
определяет язык и исполняет скрипт внутри сервера через GraalVM Polyglot
(GraalPy / GraalJS / GraalWasm / LuaJ).

Ключевые свойства:

- каждый мод — собственный контекст: глобальные переменные одного мода не
  видны другим, ошибка в одном моду не валит сервер (см. [изоляцию ошибок](#12-изоляция-ошибок));
- скрипты исполняются на главном потоке сервера — событий и таймеров
  достаточно для почти любой логики, `time.sleep` и бесконечные циклы
  запрещены;
- живой reload без рестарта: `/polyglot reload` перечитывает `mods/`.

Поддерживаемые языки: Python, JavaScript, TypeScript, Ruby, Lua, Go
(GraalWasm), WebAssembly. Скрипты — UTF-8, **без BOM**.

## 2. Первый мод за 5 минут

Структура:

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

Проверка:

1. Запустите сервер (или `/polyglot reload` на живом).
2. `/polyglot list` должен показать `hello-py v1.0.0 (python, 1 file(s))`.
3. В логе есть строка `[Polyglot] Loading mod hello-py ...` и `evaluated main.py`.
4. `/hello world` — broadcast в чат.

## 3. Манифест polyglot.mod.json

```json
{
  "id": "my-mod",
  "name": "My Mod",
  "version": "1.0.0",
  "language": "javascript"
}
```

| Поле | Обязательное | Описание |
|---|---|---|
| `id` | да | `[a-z0-9_-]`. Входит в id контента: `polyglot_<id>:<name>` |
| `name` | нет | Отображаемое имя (по умолчанию = `id`) |
| `version` | нет | Версия в `/polyglot list` |
| `language` | нет | `javascript`, `typescript`, `python`, `ruby`, `lua`, `go`, `wasm`. Если не указан — по расширению файлов |

Правила:

- без манифеста мод **молча** не грузится; невалидный JSON — мод пропущен с
  сообщением `[Polyglot] Failed to inspect ...` (см. [отладку](#11-отладка-и-диагностика));
- все файлы подходящего расширения в папке мода исполняются по порядку
  (алфавитному); «главным» обычно делают `main.py`/`main.js`;
- `id` входит в пространство имён контента — после релиза не меняйте его;
- файлы скриптов — UTF-8 без BOM (BOM в `.py` = SyntaxError на первой строке).

## 4. API уровня api.*

Стабильный высокоуровневый API. Не требует знания Java-классов Minecraft,
работает одинаково во всех языках.

### Контент

- `registerItem(name, options?, handler)` — кастомный предмет; возвращает
  итоговый id (`polyglot_<modid>:<name>`); `handler(playerName)` вызывается
  при использовании, возвращает `1` (SUCCESS) или `0` (PASS);
  `options`: `{ lore: [...], glint: true, ... }`;
- `registerBlock(name, options?)` — кастомный блок;
- `registerRecipe({...})` — рецепт.

### События

`onPlayerJoin`, `onChat`, `onBlockBreak`, `onEntityDeath`, `onEntityDamage`,
`onAttackBlock`, `onUseBlock`, `onUseItem`, `onUseEntity`, `onTick`.

Хендлеры отмены (`onAttackBlock`/`onUseBlock`/`onUseItem`/`onUseEntity`/
`onEntityDamage`) возвращают `true` для отмены действия, `false`/`None`/
`undefined` — пропустить. `onTick` — каждый серверный тик (20/с); тяжёлая
логика — через таймеры, не в `onTick`.

### Игроки и мир

`sendMessage`, `broadcast`, `sendTitle`, `sendActionBar`, `playSound`,
`spawnParticle`, `setHealth/getHealth`, `setFood`, `giveItem`, `teleport`,
`applyEffect`, `strikeLightning`, `ignite`, `spawnMob`, `setGameMode`,
`addExperience`, `damage`, `setBlock`, `getPosition`, `onlinePlayers`,
`execute("cmd")`.

Нюансы:

- `api.broadcast` пишет **только в чат** — в консоль сервера не дублирует
  (если нужно в консоль — `logger.info`);
- `api.execute("cmd")` исполняет команду от имени сервера.

### Состояние и таймеры

- `api.storeData(key, value)` / `api.getData(key, default)` — KV-хранилище
  на время работы сервера; переживает reload (в отличие от переменных
  скрипта, см. [reload](#13-reload-и-состояние));
- `api.schedule(ticks, fn)` — однократно через N тиков;
- `api.scheduleRepeat(delay, interval, fn)` — повторяющаяся задача;
- `api.registerCommand(name, fn(args) -> int)` — серверная команда;
  хендлер возвращает int (0 = провал brigadier).

### Метаданные

- `api.modId()` — id мода;
- `api.logger()` — то же, что глобальный `logger`; пишет в лог с префиксом
  `polyglot/<modid>`.

## 5. Мост mc.*: доступ к Java-классам

Если `api.*` не покрывает задачу — прямой доступ к серверу через yarn-имена
(как в исходниках Minecraft).

Конструкторы-хелперы:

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
mc.get(obj, "count")
mc.getStatic("net.minecraft.item.consume.UseAction", "NONE")
mc.set(obj, "count", 5)
r = mc.tryCall(obj, "someMethod")   # вернёт "ERR: ..." вместо исключения
```

## 6. PolyProxy: натуральный синтаксис

`mc.wrap(javaObject)` возвращает прокси, у которого методы вызываются
напрямую yarn-именами; intermediary-имена транслируются автоматически.

```python
Text = mc.wrapClass("net.minecraft.text.Text")     # класс-прокси
t = Text.literal("hi")                              # статический метод
BlockPos = mc.wrapClass("net.minecraft.util.math.BlockPos")
p = BlockPos.new(7, 8, 9)                           # конструктор

st = mc.wrap(mc.stack("minecraft:diamond", 3))
st.getCount()               # yarn-имя метода
st.proxy("getMaxCount")     # явный вызов метода как executable
st.unwrap()                 # исходный Java-объект (для api-методов)
```

Правила PolyProxy (проверено на GraalVM 25):

- `obj.method(args)` — обычный вызов (yarn или runtime-имя);
- `Klass.new(args)` — конструктор; `Klass.method(args)` — статический метод;
  `Klass.CONSTANT` — enum-константа/статическое поле;
- `obj.proxy("methodName")` — executable-член (для передачи как коллбек);
- `obj.unwrap()` — исходный Java-объект;
- в Python ловите только `except Exception` — типа `Throwable` в GraalPy нет.

## 7. Интроспекция

```python
mc.methods(obj)      # имена методов (yarn-имена вместо intermediary)
mc.fields(obj)       # имена полей
mc.classNameOf(obj)  # yarn-имя класса, напр. ...ServerPlayerEntity
mc.enums("net.minecraft.item.consume.UseAction")  # константы enum-класса
mc.diag()            # диагностика маппингов
```

## 8. Таймеры и планирование

Главный инструмент фоновой логики — `mc.every`. Сигнатура — **ровно три
аргумента**:

```python
TOKEN = mc.every(delayTicks, intervalTicks, handler)
# delayTicks   — тиков до первого выстрела
# intervalTicks — интервал между выстрелами (в тиках)
# handler      — функция без аргументов

TOKEN = mc.every(1, 40, tick40)   # первый выстрел через 1 тик, затем каждые 2 с
mc.cancel(TOKEN)                  # остановить
```

Проверенный темп на живом сервере: `interval=40` → 30 выстрелов за 60 с;
`interval=100` → 12 выстрелов за 60 с (20 тиков = 1 секунда).

Свойства и правила:

- хендлер исполняется на главном потоке сервера;
- **ошибки не убивают таймер**: исключение в хендлере перехватывается и
  логируется как `[mc.every] task failed: <исключение>` (WARN) на каждый
  неудачный выстрел; таймер продолжает работать. Это удобно как «пульс» для
  отладки темпа, но чините ошибку — лог засоряется на каждом выстреле;
- все задачи `mc.every` мода автоматически отменяются при `/polyglot reload`
  и выгрузке мода — на reload скрипт создаёт их заново (дублей нет);
- `api.schedule` / `api.scheduleRepeat` — то же, но в стабильном API.

### Таймеры замирают на паузе сервера

Все таймеры считают **серверные тики**. На выделенном сервере с
`pause-when-empty-seconds > 0` (в `server.properties`) тики замирают, когда
на сервере никого нет, — таймеры не срабатывают, пока не зайдёт игрок.
Например, таймер с интервалом 100 тиков «отстанет» на всё время паузы.

- Это нормальное поведение Minecraft, а не баг лоадера.
- Для тест-серверов, где таймеры должны идти постоянно, ставьте
  `pause-when-empty-seconds=0` в `server.properties`.
- В геймплее обычно это и нужно: «афк-заморозка» мира честно останавливает
  и ваши задачи.

## 9. Доступ к серверу при загрузке

Моды вычисляются **до** `SERVER_STARTED`, поэтому `mc.server()` во время
загрузки = `None` (null). НИКОГДА не обращайтесь к серверу на верхнем уровне
скрипта — только внутри команд, событий и таймеров.

Шаблон ожидания старта сервера:

```python
def wait_server():
    if mc.server() is None:
        return
    # сервер уже доступен: mc.player(...), mc.world(...)
    mc.cancel(TOKEN)          # обязательная отмена!

TOKEN = mc.every(1, 20, wait_server)
```

В JavaScript:

```js
var TOKEN = mc.every(1, 20, function () {
  if (mc.server() === null) return;
  // ...
  mc.cancel(TOKEN);
});
```

Для чистых `api.*`-модов это не нужно: `api.onTick`, `api.schedule`,
`api.registerCommand` и события срабатывают только при живом сервере.

## 10. Кастомный контент и ресурсы

- Идентификаторы: `id` мода и имена предметов/блоков — `[a-z0-9_-]`.
- Авто-генерируются модели/блокстейты и плейсхолдер-текстуры: кастомный
  предмет сразу виден в игре, даже без ваших файлов.
- Свои текстуры/переводы кладите в ресурс-пак мода:

```
my-mod/resourcepacks/polyglot_<modid>/assets/polyglot_<modid>/
  textures/item/<name>.png     (или textures/block/)
  lang/en_us.json, lang/ru_ru.json
  models/item/<name>.json
```

- В 1.21.4+ для предметов с не-ванильными текстурами нужны также
  определения `assets/polyglot_<modid>/items/<name>.json`.
- Пример полного набора — `examples/chaos-items` в релизном пакете.

## 11. Отладка и диагностика

### Команды

- `/polyglot list` — какие моды загружены (id, версия, язык, число файлов);
- `/polyglot reload` — перечитать `mods/` без рестарта; возвращает
  `[Polyglot] reloaded, N mod(s) loaded (was M)`.

### Что искать в логе (`logs/latest.log`)

| Что видите | Что это значит |
|---|---|
| `[Polyglot] Loading mod <id> ... (N file(s))` | мод найден и грузится |
| `evaluated <file>` | скрипт исполнился без ошибок |
| `[Polyglot] failed to evaluate` + стектрейс | ошибка исполнения скрипта: мод не работает, сервер жив |
| `[Polyglot] Failed to inspect <path>: ...MalformedJsonException` | невалидный JSON в манифесте: мод пропущен, сервер жив |
| `[mc.every] task failed: <исключение>` | исключение внутри таймер-хендлера: таймер продолжает стрелять |
| `[Polyglot] No runtime for language X` | язык не установлен (нет рантайма GraalVM в лоадере) |
| `polyglot/<modid>` | ваш `logger.*` |

### Приёмы

- Простейший пульс темпа таймера: временно бросайте исключение в хендлере и
  считайте строки `[mc.every] task failed` — так были пойманы реальные
  баги таймеров до релиза.
- `logger.info(api.modId(), ...)` — понять, какой мод пишет строку.
- Низкоуровневая отладка Java-моста: `mc.diag()`, `mc.classNameOf(obj)`,
  `mc.methods(obj)`.
- `mc.tryCall(obj, "method")` вместо `mc.call` — вернёт `"ERR: ..."` вместо
  исключения, удобно в REPL-стиле.

## 12. Изоляция ошибок

Каждый мод — отдельный контекст GraalVM. Проверено на живом сервере: ни один
из векторов не роняет сервер и не влияет на другие моды.

| Вектор | Что происходит |
|---|---|
| SyntaxError в `.py` | мод не исполняется (`failed to evaluate`), сервер жив |
| ReferenceError при исполнении `.js` | то же: мод пропущен, остальные работают |
| Невалидный JSON в `polyglot.mod.json` | `[Polyglot] Failed to inspect ...`, мод молча пропущен |
| `throw` внутри хендлера `mc.every` | WARN `[mc.every] task failed` на каждом выстреле, таймер жив, сервер жив |

Вывод: поломанный скрипт-мод не может уронить сервер или сломать соседние
моды. Но мод при этом «молчит» — смотрите лог, чтобы понять, почему.

## 13. Reload и состояние

`/polyglot reload`:

- контекст мода **переиспользуется**, скрипт исполняется заново поверх
  старого состояния: глобальные переменные сохраняют старые значения.
  Инициализация вида `COUNT = 0` НЕ сбросит счётчик. Детерминированное
  состояние — через `api.storeData/getData` (или закладывайте версию в ключ);
- слоты событий и таймеры мода сбрасываются и регистрируются заново —
  дублей хендлеров нет;
- задачи `mc.every` мода отменяются и создаются заново скриптом;
- предметы/блоки/команды перерегистрировать нельзя (реестр Minecraft не
  позволяет): `registerItem` возвращает прежний id.

## 14. Известные грабли

1. **Манифест обязателен.** Без `polyglot.mod.json` мод молча не грузится.
2. **UTF-8 без BOM.** BOM в `.py` = SyntaxError на первой строке.
3. **GraalPy**: нет `Throwable`; ловите `except Exception`. Хост-Java
   исключения могут прилетать как RuntimeError — оборачивайте рискованные
   вызовы в `try/except Exception`.
4. **`mc.server()` = None при загрузке** — см. раздел 9.
5. **Reload сохраняет глобальные переменные** — см. раздел 13.
6. **`mc.every` — 3 аргумента**: `every(delayTicks, intervalTicks, handler)`.
   Двухаргументный вызов — ошибка arity.
7. **Таймеры замирают при паузе сервера** (`pause-when-empty-seconds`) —
   см. раздел 8.
8. **`UseAction`** в 1.21.11: `net.minecraft.item.consume.UseAction` (не
   `net.minecraft.util.UseAction`).
9. **Отмена событий**: хендлеры `on*`-отмены возвращают `true` для отмены.
   В Python — `True`, в JS — `true`; `None`/`undefined`/`0` — не отменяют.
10. **`registerCommand` handler** возвращает int (0 = провал brigadier).
11. **Тики**: 20 тиков = 1 секунда. `onTick` — каждый тик; тяжёлая логика —
    через `mc.every`/`scheduleRepeat`.
12. **Текстуры**: авто-генерируются модели/блокстейты и плейсхолдеры; свои
    PNG — в `resourcepacks/polyglot_<modid>/assets/polyglot_<modid>/textures/item/`
    (или `block/`); в 1.21.4+ добавьте `items/*.json` (раздел 10).
13. **Идентификаторы**: `[a-z0-9_-]` для id мода и имён контента.
14. **Не блокируйте серверный поток**: без `time.sleep`, бесконечных циклов
    с ожиданием — только таймеры и события.
15. **Порядок загрузки файлов** мода алфавитный; общие константы между
    файлами не шарятся: каждый файл — отдельный eval поверх того же
    контекста; `X` из `main.py` виден в `utils.py`, только если `utils.py`
    исполняется ПОСЛЕ.
16. **`api.broadcast`** пишет только в чат, не в консоль.
17. **Формат логов**: `[Polyglot] <что> failed: <исключение>`; ваш
    `logger.*` — с префиксом `polyglot/<modid>`.

## 15. FAQ

**Таймер стреляет вдвое реже, чем должен. Почему?**
Скорее всего сервер стоит на паузе (`pause-when-empty-seconds > 0`, игроков
нет) — тики замирают, интервал «растягивается». Проверьте
`server.properties` или зайдите на сервер.

**Задача `mc.every` срабатывает каждый тик. Это баг?**
Проверьте сигнатуру: `mc.every(delayTicks, intervalTicks, handler)` — три
аргумента. Двухаргументный вызов не даст желаемого интервала.

**Мод не появился в `/polyglot list`.**
Три типовые причины: нет `polyglot.mod.json`; JSON невалиден (ищите
`Failed to inspect` в логе); скрипт упал при исполнении (ищите
`failed to evaluate`).

**Переменная обнуляется на reload, но счётчик продолжает расти.**
Контекст переиспользуется: `COUNT = 0` при повторном исполнении не помогает,
если таймер из прошлого запуска жив — он и продолжает писать в `COUNT`.
После reload таймеры пересоздаются скриптом, но глобальные значения —
старые. Используйте `api.storeData/getData`.

**Как вернуть предмет по имени?**
`mc.item("polyglot_<modid>:<name>")` — Item из реестра, дальше
`mc.stack(...)` / `api.giveItem(...)`.

**Как выполнить команду от сервера?**
`api.execute("say hi")`. От игрока — через `mc.*` и `ServerPlayerEntity`
(см. разделы 5–6).

**Почему broadcast не виден в консоли?**
Так задумано: `api.broadcast` — только чат. Для консоли — `logger.info`.

## 16. Чеклист готовности мода

- [ ] `polyglot.mod.json` с уникальным `id`, UTF-8 без BOM
- [ ] Скрипт исполняется без ошибок: в логе есть `evaluated <file>`
- [ ] Нет обращений к `mc.server()`/`mc.player()` на верхнем уровне
- [ ] Все вызовы `mc.every` — с тремя аргументами
- [ ] Таймеры `mc.every` отменяются (`mc.cancel`) или переживают reload без дублей
- [ ] Хендлеры отмены событий возвращают `true` для отмены
- [ ] `/polyglot list` показывает мод, команды работают
- [ ] `/polyglot reload` не создаёт дублей событий (проверить лог)
- [ ] Тест на паузе: поведение таймеров при пустом сервере понятно
