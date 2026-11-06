[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Контейнеры

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Подробные страницы команд: [UO.LastContainer](RU-API-UO-LastContainer)

Чтение содержимого, открытие и выбор контейнера назначения. Закрытый или ещё не загруженный контейнер не даёт клиенту полного списка предметов.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Backpack | [UO.Backpack](RU-UO-Topic-containers#uobackpack) |
| Bank | [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uoobjatlayerex) · [UO.OpenContainer](RU-UO-Topic-containers#uoopencontainer-1) |
| OpenContainer | [UO.OpenContainer](RU-UO-Topic-containers#uoopencontainer-1) |
| LastContainer | [UO.LastContainer](RU-UO-Topic-containers#uolastcontainer) |
| ContainerOf | [UO.ContainerOf](RU-UO-Topic-containers#uocontainerof) · [UO.GetParent](RU-UO-Topic-containers#uogetparent) |
| IsContainer | [UO.IsContainer](RU-UO-Topic-containers#uoiscontainer) |
| Вложенные контейнеры | [UO.GetContent](RU-UO-Topic-containers#uogetcontent) · [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uofindtypeex) · [UO.FindTypesArrayEx](RU-UO-Topic-search-Part-2#uofindtypesarrayex) |
| Receiving Container | [UO.SetReceivingContainer](RU-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](RU-UO-Topic-containers#uounsetreceivingcontainer) |
| Catch Bag | [UO.SetCatchBag](RU-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](RU-UO-Topic-containers#uounsetcatchbag) |
| Container Transfers | [UO.MoveItem](RU-UO-Topic-items-Part-2#uomoveitem) · [UO.MoveItems](RU-UO-Topic-items-Part-2#uomoveitems) · [UO.MassMove](RU-UO-Topic-items#uomassmove-1) · [UO.EmptyContainer](RU-UO-Topic-items#uoemptycontainer) |

<a id="все-команды-темы"></a>
## Все команды темы

### Backpack / Ground

[UO.Backpack](RU-UO-Topic-containers#uobackpack) · [UO.Ground](RU-UO-Topic-containers#uoground)

### OpenContainer

[UO.OpenContainer](RU-UO-Topic-containers#uoopencontainer-1)

### LastContainer

[UO.LastContainer](RU-UO-Topic-containers#uolastcontainer)

### ContainerOf

[UO.ContainerOf](RU-UO-Topic-containers#uocontainerof) · [UO.GetParent](RU-UO-Topic-containers#uogetparent) · [UO.ContainerOff](RU-UO-Topic-containers#uocontaineroff)

### IsContainer

[UO.IsContainer](RU-UO-Topic-containers#uoiscontainer)

### Вложенные контейнеры

[UO.GetContent](RU-UO-Topic-containers#uogetcontent)

### Приемный контейнер

[UO.SetReceivingContainer](RU-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](RU-UO-Topic-containers#uounsetreceivingcontainer)

### Поймать мешок

[UO.SetCatchBag](RU-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](RU-UO-Topic-containers#uounsetcatchbag)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.OpenContainer

[Параметры, результат и все сценарии](RU-UO-Topic-containers#uoopencontainer-1)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Параметры, результат и все сценарии](RU-UO-Topic-items#uoemptycontainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Полное описание команд

---

<a name="uo-backpack"></a>
## UO.Backpack

[Українська](UO-Topic-containers#uobackpack) · [Русский](RU-UO-Topic-containers#uobackpack) · [English](EN-UO-Topic-containers#uobackpack) · [Deutsch](DE-UO-Topic-containers#uobackpack) · [Français](FR-UO-Topic-containers#uobackpack) · [Italiano](IT-UO-Topic-containers#uobackpack) · [Español](ES-UO-Topic-containers#uobackpack) · [繁體中文](ZH-TW-UO-Topic-containers#uobackpack) · [日本語](JA-UO-Topic-containers#uobackpack) · [한국어](KO-UO-Topic-containers#uobackpack)

<a name="uo-backpack-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Backpack();
```

Возвращает ID надетого рюкзака текущего персонажа.

<a name="uo-backpack-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-backpack-возвращает"></a>
### Возвращает

int — serial/ID, не graphic/type, слой, количество предметов или bool. 0 — текущего объекта нет. Сохраняются все 32 бита serial; проверяйте != 0, не == true или > 0. Сохранённый результат сам не обновляется. Ищет неудалённый предмет на слое Backpack текущего Player. Нет/уничтожен Player, нет рюкзака или сумка удалена — 0. Возвращает контейнер, не содержимое; новую сумку не создаёт.

<a name="uo-backpack-поведение"></a>
### Поведение

- Параметров нет. Читает локальные данные через Invoke на игровом потоке; отмена скрипта прерывает ожидание этого потока. Не посылает пакет, не открывает контейнер/target и не переносит предмет.
- Встроенное self/backpack без скобок читается заново, если его не перекрыла переменная скрипта. Строковые имена обрабатывает принимающая команда. В назначении переноса "self" означает рюкзак, а UO.Self() возвращает serial персонажа. Для ID контейнера явно используйте UO.Backpack().
- World.Clear удаляет Player; последующие чтения дают 0. Вход в мир или замена надетой сумки могут изменить ID. Отдельные чтения не атомарны. Ненулевой ID не доказывает подключение, разрешение сервера или загрузку содержимого.

<a name="uo-backpack-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-backpack-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="uo-backpack-1-прочитать-и-вывести-id--прямой-скрипт"></a>
#### 1. Прочитать и вывести ID — прямой скрипт

**Параметры и ход выполнения:**

- id сохраняет результат одного вызова; HEX форматирует serial для журнала. Пример ничего не выбирает и не использует.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-backpack-2-обнаружить-изменение-id--функция-сценария"></a>
#### 2. Обнаружить изменение ID — функция сценария

**Параметры и ход выполнения:**

- before/after читаются с интервалом 250 мс. UO.Wait добавлен только в пример. Равенство означает одинаковые конечные ID; промежуточные изменения могут быть пропущены.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-backpack-3-полная-функция-isownserial--класс-сценария"></a>
#### 3. Полная функция IsOwnSerial — класс сценария

**Параметры и ход выполнения:**

- candidate — сохранённый ID LastTarget. IsOwnSerial(candidate) принимает один serial и возвращает bool: true для текущего ненулевого собственного ID, иначе false. Определение функции приведено полностью; target не изменяется.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-backpack-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containerof"></a>
## UO.ContainerOf

[Українська](UO-Topic-containers#uocontainerof) · [Русский](RU-UO-Topic-containers#uocontainerof) · [English](EN-UO-Topic-containers#uocontainerof) · [Deutsch](DE-UO-Topic-containers#uocontainerof) · [Français](FR-UO-Topic-containers#uocontainerof) · [Italiano](IT-UO-Topic-containers#uocontainerof) · [Español](ES-UO-Topic-containers#uocontainerof) · [繁體中文](ZH-TW-UO-Topic-containers#uocontainerof) · [日本語](JA-UO-Topic-containers#uocontainerof) · [한국어](KO-UO-Topic-containers#uocontainerof)

<a name="uo-containerof-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ContainerOf(object? name);
```

Читает непосредственного родителя предмета.

<a name="uo-containerof-параметры"></a>
### Параметры

- `name` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

<a name="uo-containerof-возвращает"></a>
### Возвращает

string вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

<a name="uo-containerof-поведение"></a>
### Поведение

- Читается поле Container локального предмета, без рекурсивного обхода и обращения к серверу. Проверяйте Exists до интерпретации нулевого результата. Ground использует два допустимых представления.

<a name="uo-containerof-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-containerof-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="uo-containerof-1-узнать-контейнер-предмета--прямой-скрипт"></a>
#### 1. Узнать контейнер предмета — прямой скрипт

**Параметры и ход выполнения:**

- item — serial найденной стопки. type=0x0EED передаётся только FindType.
- parent обозначает непосредственный рюкзак, не персонажа, в котором находится рюкзак.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-2-узнать-владельца-рюкзака--функция-сценария"></a>
#### 2. Узнать владельца рюкзака — функция сценария

**Параметры и ход выполнения:**

- Аргументом является сам рюкзак.
- Родителем экипированного рюкзака будет serial персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-3-проверить-предмет-на-земле--класс-сценария"></a>
#### 3. Проверить предмет на земле — класс сценария

**Параметры и ход выполнения:**

- GetContent("ground") даёт ID предметов вне контейнеров.
- Оба представления земли допустимы. Одного нулевого родителя без Exists недостаточно для вывода о положении предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containerof-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Параметры:** `name` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocontainerof).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containeroff"></a>
## UO.ContainerOff

[Українська](UO-Topic-containers#uocontaineroff) · [Русский](RU-UO-Topic-containers#uocontaineroff) · [English](EN-UO-Topic-containers#uocontaineroff) · [Deutsch](DE-UO-Topic-containers#uocontaineroff) · [Français](FR-UO-Topic-containers#uocontaineroff) · [Italiano](IT-UO-Topic-containers#uocontaineroff) · [Español](ES-UO-Topic-containers#uocontaineroff) · [繁體中文](ZH-TW-UO-Topic-containers#uocontaineroff) · [日本語](JA-UO-Topic-containers#uocontaineroff) · [한국어](KO-UO-Topic-containers#uocontaineroff)

<a name="uo-containeroff-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ContainerOff();
```

Сбрасывает назначенный получающий контейнер runtime.

<a name="uo-containeroff-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-containeroff-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-containeroff-поведение"></a>
### Поведение

- Вызывает UnsetReceivingContainer и записывает State.ReceivingContainer=0. Следующие операции Grab без явного назначения используют рюкзак, если он доступен. Предметы не перемещаются и окно контейнера не закрывается.

<a name="uo-containeroff-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-containeroff-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="uo-containeroff-1-сбросить-назначение--прямой-скрипт"></a>
#### 1. Сбросить назначение — прямой скрипт

**Параметры и ход выполнения:**

- Состояние ReceivingContainer становится 0.

```csharp
UO.ContainerOff();
```

<a name="uo-containeroff-2-сброс-после-назначения--функция-сценария"></a>
#### 2. Сброс после назначения — функция сценария

**Параметры и ход выполнения:**

- Назначение очищается; действие не перемещает содержимое.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="uo-containeroff-3-повторный-сброс--класс-сценария"></a>
#### 3. Повторный сброс — класс сценария

**Параметры и ход выполнения:**

- Нулевое состояние допускает повторный сброс.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containeroff-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontent"></a>
## UO.GetContent

[Українська](UO-Topic-containers#uogetcontent) · [Русский](RU-UO-Topic-containers#uogetcontent) · [English](EN-UO-Topic-containers#uogetcontent) · [Deutsch](DE-UO-Topic-containers#uogetcontent) · [Français](FR-UO-Topic-containers#uogetcontent) · [Italiano](IT-UO-Topic-containers#uogetcontent) · [Español](ES-UO-Topic-containers#uogetcontent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetcontent) · [日本語](JA-UO-Topic-containers#uogetcontent) · [한국어](KO-UO-Topic-containers#uogetcontent)

<a name="uo-getcontent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetContent(object? id);
```

Читает прямое содержимое контейнера или загруженные предметы на земле.

<a name="uo-getcontent-параметры"></a>
### Параметры

- `id` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type. Строки my/backpack выбирают рюкзак. Только явные 0, "0" или "ground" выбирают землю. Неизвестный алиас, отсутствующий рюкзак, отрицательный ID или неподходящий вид значения дают пустой массив.

<a name="uo-getcontent-возвращает"></a>
### Возвращает

Array<int> — serial каждого прямого дочернего предмета. Для ground/0 — предметы вне контейнеров; учитываются обе обычные отметки земли 0 и 0xFFFFFFFF. Без записей возвращается пустой Array. Список содержит ID, не type и не слои.

<a name="uo-getcontent-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Нет рекурсивного обхода вложенных сумок, сортировки по расстоянию, фильтра Ignore или FindDistance/FindVertical. Снимок обычного FindType не меняется.
- Неоткрытый сундук может выглядеть пустым: отсутствие полученных данных не доказывает пустоту на сервере. Сначала используйте открытие контейнера и дождитесь его содержимого.

<a name="uo-getcontent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getcontent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontent-1-получить-размер-списка--прямой-скрипт"></a>
#### 1. Получить размер списка — прямой скрипт

**Параметры и ход выполнения:**

- ID="backpack" — рюкзак текущего персонажа, только прямые вложенные предметы.
- Длина — число записей/ID. Это не сумма Amount в стопках. Пустой список даёт 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontent-2-обойти-все-найденные-id--функция-сценария"></a>
#### 2. Обойти все найденные ID — функция сценария

**Параметры и ход выполнения:**

- ID="backpack" — рюкзак текущего персонажа, только прямые вложенные предметы.
- items[i] — числовой serial. Hex используется только для вывода. Цикл не обращается за последним индексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcontent-3-проверить-первую-запись-перед-чтением--класс-сценария"></a>
#### 3. Проверить первую запись перед чтением — класс сценария

**Параметры и ход выполнения:**

- ID="backpack" — рюкзак текущего персонажа, только прямые вложенные предметы.
- Проверяются две разные вещи: запись в снимке и существование объекта сейчас. Порядок без явной сортировки не означает близость.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getcontent-4-получить-все-загруженные-предметы-земли--прямой-скрипт"></a>
#### 4. Получить все загруженные предметы земли — прямой скрипт

**Параметры и ход выполнения:**

- ID="ground" явно выбирает землю. NPC/игроки в этот список не включаются.
- Радиус поиска здесь не ограничивается FindDistance. Для фильтра type и расстояния есть GetWorldItems(type,color,distance).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**Параметры:** `id` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparent"></a>
## UO.GetParent

[Українська](UO-Topic-containers#uogetparent) · [Русский](RU-UO-Topic-containers#uogetparent) · [English](EN-UO-Topic-containers#uogetparent) · [Deutsch](DE-UO-Topic-containers#uogetparent) · [Français](FR-UO-Topic-containers#uogetparent) · [Italiano](IT-UO-Topic-containers#uogetparent) · [Español](ES-UO-Topic-containers#uogetparent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetparent) · [日本語](JA-UO-Topic-containers#uogetparent) · [한국어](KO-UO-Topic-containers#uogetparent)

<a name="uo-getparent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetParent(object? objID);
```

Читает непосредственного родителя предмета.

<a name="uo-getparent-параметры"></a>
### Параметры

- `objID` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

<a name="uo-getparent-возвращает"></a>
### Возвращает

int — serial контейнера/персонажа-владельца. Для предмета на земле это 0 или -1 (биты 0xFFFFFFFF), в зависимости от записи клиента. Для неизвестного объекта или Mobile — 0. Это не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

<a name="uo-getparent-поведение"></a>
### Поведение

- Читается поле Container локального предмета, без рекурсивного обхода и обращения к серверу. Проверяйте Exists до интерпретации нулевого результата. Ground использует два допустимых представления.

<a name="uo-getparent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getparent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getparent-1-узнать-контейнер-предмета--прямой-скрипт"></a>
#### 1. Узнать контейнер предмета — прямой скрипт

**Параметры и ход выполнения:**

- item — serial найденной стопки. type=0x0EED передаётся только FindType.
- parent обозначает непосредственный рюкзак, не персонажа, в котором находится рюкзак.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-2-узнать-владельца-рюкзака--функция-сценария"></a>
#### 2. Узнать владельца рюкзака — функция сценария

**Параметры и ход выполнения:**

- Аргументом является сам рюкзак.
- Родителем экипированного рюкзака будет serial персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-3-проверить-предмет-на-земле--класс-сценария"></a>
#### 3. Проверить предмет на земле — класс сценария

**Параметры и ход выполнения:**

- GetContent("ground") даёт ID предметов вне контейнеров.
- Оба представления земли допустимы. Одного нулевого родителя без Exists недостаточно для вывода о положении предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ground"></a>
## UO.Ground

[Українська](UO-Topic-containers#uoground) · [Русский](RU-UO-Topic-containers#uoground) · [English](EN-UO-Topic-containers#uoground) · [Deutsch](DE-UO-Topic-containers#uoground) · [Français](FR-UO-Topic-containers#uoground) · [Italiano](IT-UO-Topic-containers#uoground) · [Español](ES-UO-Topic-containers#uoground) · [繁體中文](ZH-TW-UO-Topic-containers#uoground) · [日本語](JA-UO-Topic-containers#uoground) · [한국어](KO-UO-Topic-containers#uoground)

<a name="uo-ground-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Ground();
```

Возвращает специальное обозначение земли для параметра контейнера поиска или места назначения переноса.

<a name="uo-ground-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-ground-возвращает"></a>
### Возвращает

int, всегда 0. Этот ноль — допустимое обозначение земли, а не false, не ошибка поиска, не ID предмета, graphic, номер карты или координата. Не проверяйте Ground() как признак успеха; проверяйте результат поиска или переноса, которому передали это значение.

<a name="uo-ground-поведение"></a>
### Поведение

- Параметров нет. Сам вызов Ground() ничего не ищет, не перемещает, не открывает target, не отправляет пакеты и не меняет результаты предыдущего поиска. До входа в игру тоже возвращает 0.
- Передавайте в позицию container/destination команд FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx или MoveItem. Поиск видит загруженные объекты мира, но не загружает далёкие клетки. Для переноса на землю X/Y/Z — координаты мира, не пиксели окна контейнера.
- FindType(type, color) по-прежнему ищет в инвентаре: второй параметр — цвет. Для земли пишите FindType(type, color, UO.Ground()). В старых компактных FindType/MoveItem число -1 обозначает инвентарь; в совместимых FindTypeEx/FindTypesArrayEx/CountEx -1 также допускается как земля. Используйте UO.Ground() или явное имя ground, не переносите числовые обозначения между разными командами без проверки.
- Различия обозначений между командами и примеры выше описывают этот клиент.

<a name="uo-ground-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ground-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="uo-ground-1-прочитать-обозначение-земли--прямой-скрипт"></a>
#### 1. Прочитать обозначение земли — прямой скрипт

**Параметры и ход выполнения:**

- destination получает int 0, Print выводит это число. Сам вызов ничего не выбрасывает.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="uo-ground-2-найти-стопку-золота-на-земле--функция-сценария"></a>
#### 2. Найти стопку золота на земле — функция сценария

**Параметры и ход выполнения:**

- 0x0EED — графика золота; второй -1 означает любой hue. Ground() задаёт поиск в мире, false отключает рекурсию контейнеров. FindTypeEx возвращает один serial или 0 при отсутствии результата. != 0 проверяет этот serial. Используются текущие FindDistance/FindVertical и список Ignore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ground-3-полная-функция-для-поиска-двух-график-на-земле--класс-сценария"></a>
#### 3. Полная функция для поиска двух график на земле — класс сценария

**Параметры и ход выполнения:**

- FindGroundTypes(firstType, secondType, radius, height) ищет золото 0x0EED и чёрный жемчуг 0x0F7A с radius=5 и height=10. объявление переменной types[1] создаёт две ячейки; colors[0] и containers[0] — по одной. Целая стопка считается одним результатом; типы/цвета — альтернативы, пересекающиеся контейнеры не дублируют ID. Функция возвращает сохранённый массив serial; Finally восстанавливает оба предела. Main выводит каждый ID. Код функции приведён полностью.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="uo-ground-4-перенести-известный-предмет-на-клетку-персонажа--прямой-скрипт"></a>
#### 4. Перенести известный предмет на клетку персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Замените 0x40001001 на serial доступного предмета. IsObjectExists сначала проверяет загруженный объект. MoveItem(item, amount, destination, X, Y, Z): amount=0 — вся стопка, Ground() — земля, GetX/GetY/GetZ — мировая клетка персонажа. result равен 1, если клиент принял запрос переноса, иначе 0. Это результат MoveItem, а не Ground(), и не подтверждение доставки от сервера.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ground-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iscontainer"></a>
## UO.IsContainer

[Українська](UO-Topic-containers#uoiscontainer) · [Русский](RU-UO-Topic-containers#uoiscontainer) · [English](EN-UO-Topic-containers#uoiscontainer) · [Deutsch](DE-UO-Topic-containers#uoiscontainer) · [Français](FR-UO-Topic-containers#uoiscontainer) · [Italiano](IT-UO-Topic-containers#uoiscontainer) · [Español](ES-UO-Topic-containers#uoiscontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uoiscontainer) · [日本語](JA-UO-Topic-containers#uoiscontainer) · [한국어](KO-UO-Topic-containers#uoiscontainer)

<a name="uo-iscontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsContainer(object? objID);
```

Проверяет флаг Container в tiledata графического типа загруженного предмета.

<a name="uo-iscontainer-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="uo-iscontainer-возвращает"></a>
### Возвращает

int 1 — известный предмет имеет признак контейнера в данных его graphic. int 0 — такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-iscontainer-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.

<a name="uo-iscontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-iscontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="uo-iscontainer-1-проверить-последний-использованный-предмет--прямой-скрипт"></a>
#### 1. Проверить последний использованный предмет — прямой скрипт

**Параметры и ход выполнения:**

- item — serial объекта lastobject, а не его type.
- Команда читает только признак контейнера и не открывает его.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-2-выбрать-контейнер-перед-поиском--функция-сценария"></a>
#### 2. Выбрать контейнер перед поиском — функция сценария

**Параметры и ход выполнения:**

- bag должен быть выбран заранее и содержимое должно быть известно клиенту.
- FindType получает type золота, любой hue и serial контейнера. Пустой результат не доказывает, что серверный контейнер пуст.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-3-отдельно-проверить-наличие-и-классификацию--класс-сценария"></a>
#### 3. Отдельно проверить наличие и классификацию — класс сценария

**Параметры и ход выполнения:**

- Exists и IsContainer отвечают на разные вопросы об одном serial.
- При неподходящих или ещё недоступных tiledata классификация может отличаться от ожидаемой; не используйте её как проверку прав на сундук.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iscontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiscontainer): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastcontainer"></a>
## UO.LastContainer

[Українська](UO-Topic-containers#uolastcontainer) · [Русский](RU-UO-Topic-containers#uolastcontainer) · [English](EN-UO-Topic-containers#uolastcontainer) · [Deutsch](DE-UO-Topic-containers#uolastcontainer) · [Français](FR-UO-Topic-containers#uolastcontainer) · [Italiano](IT-UO-Topic-containers#uolastcontainer) · [Español](ES-UO-Topic-containers#uolastcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uolastcontainer) · [日本語](JA-UO-Topic-containers#uolastcontainer) · [한국어](KO-UO-Topic-containers#uolastcontainer)

<a name="uo-lastcontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastContainer();
```

Читает serial последнего контейнера.

<a name="uo-lastcontainer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-lastcontainer-возвращает"></a>
### Возвращает

int — сохранённый serial; 0 означает, что serial не установлен. Это не bool и не graphic/type; ненулевой ID может уже отсутствовать в мире.

<a name="uo-lastcontainer-поведение"></a>
### Поведение

- Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-lastcontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-lastcontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastContainer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastcontainer-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает serial последнего контейнера.

```csharp
var id = UO.LastContainer();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastcontainer-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastContainer();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastcontainer-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.LastContainer();
        UO.Wait(500);
        var after = UO.LastContainer();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastcontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-lastcontainer-uolastcontainer--uolastcontainer"></a>
#### `UO.LastContainer()` — `UO.LastContainer()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opencontainer"></a>
## UO.OpenContainer

[Українська](UO-Topic-containers#uoopencontainer-1) · [Русский](RU-UO-Topic-containers#uoopencontainer-1) · [English](EN-UO-Topic-containers#uoopencontainer-1) · [Deutsch](DE-UO-Topic-containers#uoopencontainer-1) · [Français](FR-UO-Topic-containers#uoopencontainer-1) · [Italiano](IT-UO-Topic-containers#uoopencontainer-1) · [Español](ES-UO-Topic-containers#uoopencontainer-1) · [繁體中文](ZH-TW-UO-Topic-containers#uoopencontainer-1) · [日本語](JA-UO-Topic-containers#uoopencontainer-1) · [한국어](KO-UO-Topic-containers#uoopencontainer-1)

<a name="uo-opencontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

Запрашивает открытие контейнера.

<a name="uo-opencontainer-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `timeout` — Необязательный int, миллисекунды; по умолчанию 0. Отрицательное значение не добавляет ожидания.

<a name="uo-opencontainer-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-opencontainer-поведение"></a>
### Поведение

- Bridge.OpenContainer вызывает UseObject(id), затем UO.Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.
- Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.

<a name="uo-opencontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-opencontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает открытие контейнера.

```csharp
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.OpenContainer вызывает UseObject(id), затем UO.Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opencontainer-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opencontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-opencontainer-uoopencontainerid--uoopencontainerany"></a>
#### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**Параметры:** `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a name="uo-opencontainer-uoopencontainerid-timeout--uoopencontaineranyany"></a>
#### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**Параметры:** `id` (Any), `timeout` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(timeout)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcatchbag"></a>
## UO.SetCatchBag

[Українська](UO-Topic-containers#uosetcatchbag) · [Русский](RU-UO-Topic-containers#uosetcatchbag) · [English](EN-UO-Topic-containers#uosetcatchbag) · [Deutsch](DE-UO-Topic-containers#uosetcatchbag) · [Français](FR-UO-Topic-containers#uosetcatchbag) · [Italiano](IT-UO-Topic-containers#uosetcatchbag) · [Español](ES-UO-Topic-containers#uosetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uosetcatchbag) · [日本語](JA-UO-Topic-containers#uosetcatchbag) · [한국어](KO-UO-Topic-containers#uosetcatchbag)

<a name="uo-setcatchbag-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="uo-setcatchbag-параметры"></a>
### Параметры

- `container` — Serial контейнера, его сохранённое имя, "backpack" или "my". 0 снимает назначение. Без аргументов используется lastobject — последний применённый объект, а не сброс. Если имя не разрешилось в положительный serial, назначение снимается. Сама установка не проверяет серверную доступность и пригодность объекта для переноса.

<a name="uo-setcatchbag-возвращает"></a>
### Возвращает

void: возвращаемого значения нет. Нельзя использовать var result = UO.SetCatchBag(...), if UO.SetCatchBag(...) или ожидать число 1 в качестве подтверждения. Реальное перемещение выполняет отдельная команда, например Grab.

<a name="uo-setcatchbag-поведение"></a>
### Поведение

- UO.SetCatchBag() и UO.SetReceivingContainer() имеют разные значения формы без аргументов: первая берёт lastobject, вторая сбрасывает контейнер.
- Явный сброс: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() либо UO.SetCatchBag(0). После сброса Grab без отдельного назначения использует свой рюкзак.
- Установленный serial не означает, что сервер разрешит положить туда предмет. Дистанция, существование и доступность проверяются при фактическом переносе.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-setcatchbag-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setcatchbag-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="uo-setcatchbag-1-явно-назначить-свой-рюкзак--прямой-скрипт"></a>
#### 1. Явно назначить свой рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Единственный параметр container получает строку "backpack". Runtime разрешает её в serial своего рюкзака.
- Вызов записан отдельной строкой без var result, потому что возвращает Unit. Сообщение Print описывает настройку, а не подтверждает перенос предмета.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="uo-setcatchbag-2-выбрать-последний-использованный-контейнер--функция-сценария"></a>
#### 2. Выбрать последний использованный контейнер — функция сценария

**Параметры и ход выполнения:**

- У этой перегрузки параметров нет: внутри используется имя lastobject.
- Пустые скобки не означают сброс. Предварительно выберите подходящий контейнер обычным двойным кликом. Доступность сумки для реального переноса зависит от текущего состояния игры.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="uo-setcatchbag-3-задать-конкретный-serial-и-затем-вернуть-стандартное-назначение--класс-сценария"></a>
#### 3. Задать конкретный serial и затем вернуть стандартное назначение — класс сценария

**Параметры и ход выполнения:**

- В первом вызове container=bag содержит hex-строку serial. 0x40001234 — пример, его требуется заменить своим значением.
- Во втором вызове container=0 снимает назначение. Следующие Grab без явного контейнера используют рюкзак.
- Сброс находится после предполагаемого блока переносов. Установка и сброс не возвращают результат и не перемещают предметы сами по себе.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcatchbag-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**Параметры:** `container` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setreceivingcontainer"></a>
## UO.SetReceivingContainer

[Українська](UO-Topic-containers#uosetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uosetreceivingcontainer) · [English](EN-UO-Topic-containers#uosetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uosetreceivingcontainer) · [Français](FR-UO-Topic-containers#uosetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uosetreceivingcontainer) · [Español](ES-UO-Topic-containers#uosetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uosetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uosetreceivingcontainer)

<a name="uo-setreceivingcontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

Задаёт контейнер приёма для будущего Grab.

<a name="uo-setreceivingcontainer-параметры"></a>
### Параметры

- `id` — Необязательный serial/алиас. "my"/"backpack" — текущий рюкзак. Положительный ID сохраняется без проверки существования; 0/отрицательный/нет аргумента очищает настройку.

<a name="uo-setreceivingcontainer-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setreceivingcontainer-поведение"></a>
### Поведение

- Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.
- После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-setreceivingcontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setreceivingcontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="uo-setreceivingcontainer-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Задаёт контейнер приёма для будущего Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="uo-setreceivingcontainer-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="uo-setreceivingcontainer-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setreceivingcontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetreceivingcontainer): `bridge.SetReceivingContainer(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetcatchbag"></a>
## UO.UnsetCatchBag

[Українська](UO-Topic-containers#uounsetcatchbag) · [Русский](RU-UO-Topic-containers#uounsetcatchbag) · [English](EN-UO-Topic-containers#uounsetcatchbag) · [Deutsch](DE-UO-Topic-containers#uounsetcatchbag) · [Français](FR-UO-Topic-containers#uounsetcatchbag) · [Italiano](IT-UO-Topic-containers#uounsetcatchbag) · [Español](ES-UO-Topic-containers#uounsetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetcatchbag) · [日本語](JA-UO-Topic-containers#uounsetcatchbag) · [한국어](KO-UO-Topic-containers#uounsetcatchbag)

<a name="uo-unsetcatchbag-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UnsetCatchBag();
```

Очищает контейнер приёма для Grab.

<a name="uo-unsetcatchbag-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-unsetcatchbag-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-unsetcatchbag-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-unsetcatchbag-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unsetcatchbag-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Очищает контейнер приёма для Grab.

```csharp
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="uo-unsetcatchbag-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetcatchbag-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-7).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[Українська](UO-Topic-containers#uounsetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uounsetreceivingcontainer) · [English](EN-UO-Topic-containers#uounsetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uounsetreceivingcontainer) · [Français](FR-UO-Topic-containers#uounsetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uounsetreceivingcontainer) · [Español](ES-UO-Topic-containers#uounsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uounsetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uounsetreceivingcontainer)

<a name="uo-unsetreceivingcontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UnsetReceivingContainer();
```

Очищает сохранённый контейнер приёма.

<a name="uo-unsetreceivingcontainer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-unsetreceivingcontainer-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-unsetreceivingcontainer-поведение"></a>
### Поведение

- UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-unsetreceivingcontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unsetreceivingcontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Очищает сохранённый контейнер приёма.

```csharp
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="uo-unsetreceivingcontainer-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetreceivingcontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
