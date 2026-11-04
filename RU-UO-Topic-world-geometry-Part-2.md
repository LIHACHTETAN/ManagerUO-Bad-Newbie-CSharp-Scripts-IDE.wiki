[Українська](UO-Topic-world-geometry-Part-2) · [Русский](RU-UO-Topic-world-geometry-Part-2) · [English](EN-UO-Topic-world-geometry-Part-2) · [Deutsch](DE-UO-Topic-world-geometry-Part-2) · [Français](FR-UO-Topic-world-geometry-Part-2) · [Italiano](IT-UO-Topic-world-geometry-Part-2) · [Español](ES-UO-Topic-world-geometry-Part-2) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2) · [日本語](JA-UO-Topic-world-geometry-Part-2) · [한국어](KO-UO-Topic-world-geometry-Part-2)

# Мир и Геометрия — 2

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## Части справочника

[1](RU-UO-Topic-world-geometry) · [2](RU-UO-Topic-world-geometry-Part-2)

## Полное описание команд

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry-Part-2#uogetz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uogetz) · [English](EN-UO-Topic-world-geometry-Part-2#uogetz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uogetz) · [Français](FR-UO-Topic-world-geometry-Part-2#uogetz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uogetz) · [Español](ES-UO-Topic-world-geometry-Part-2#uogetz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uogetz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uogetz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uogetz)

<a name="uo-getz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

Читает поле Z загруженного объекта или текущего персонажа.

<a name="uo-getz-параметры"></a>
### Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

<a name="uo-getz-возвращает"></a>
### Возвращает

int — высота Z. Для неизвестного объекта возвращается 0. Ноль также является допустимой координатой. Высота может быть отрицательной; это не слой экипировки и не индекс статики.

<a name="uo-getz-поведение"></a>
### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.
- Для персонажа или предмета на земле это координата мира. У предмета внутри контейнера X/Y задают положение внутри гампа; команда не переводит их в мировые координаты владельца.
- Читается текущая координата объекта. Ожидающие подтверждения шаги не превращаются этой командой в расчёт маршрута.

<a name="uo-getz-пример-csx"></a>
### Пример .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getz-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1-прочитать-свою-координату--прямой-скрипт"></a>
#### 1. Прочитать свою координату — прямой скрипт

**Параметры и ход выполнения:**

- Форма без аргумента выбирает self, текущего персонажа.
- position содержит высота Z, а не serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2-сравнить-с-выбранным-персонажем--функция-сценария"></a>
#### 2. Сравнить с выбранным персонажем — функция сценария

**Параметры и ход выполнения:**

- lasttarget должен указывать на загруженного персонажа или предмет на земле.
- delta — разность по одной оси. Она не является длиной маршрута; значение может быть отрицательным.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3-запомнить-точку-и-сравнить-позднее--класс-сценария"></a>
#### 3. Запомнить точку и сравнить позднее — класс сценария

**Параметры и ход выполнения:**

- id="self" — явная форма выбора персонажа. UO.Wait=500 миллисекунд.
- Сравнение показывает изменение только оси Z. Изменение другой оси или поворот здесь не учитываются.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getz-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz): `GetZ("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry-Part-2#uoisminetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisminetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoisminetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisminetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisminetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisminetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisminetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisminetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisminetile)

<a name="uo-isminetile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsMineTile(object? x, object? y);
```

Проверяет признаки клетки по локальным данным карты.

<a name="uo-isminetile-параметры"></a>
### Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

<a name="uo-isminetile-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

<a name="uo-isminetile-поведение"></a>
### Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsMineTile: Static/Multi с StaticFilters.IsRock либо именем, содержащим cave, mountain или rock без учёта регистра.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

<a name="uo-isminetile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isminetile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsMineTile: Static/Multi с StaticFilters.IsRock либо именем, содержащим cave, mountain или rock без учёта регистра.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isminetile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoisminetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeisminetile): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry-Part-2#uoistreetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoistreetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoistreetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoistreetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoistreetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoistreetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoistreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoistreetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoistreetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoistreetile)

<a name="uo-istreetile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Проверяет признаки клетки по локальным данным карты.

<a name="uo-istreetile-параметры"></a>
### Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

<a name="uo-istreetile-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

<a name="uo-istreetile-поведение"></a>
### Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

<a name="uo-istreetile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-istreetile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-istreetile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoistreetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeistreetile): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry-Part-2#uoiswatertile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoiswatertile) · [English](EN-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoiswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoiswatertile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoiswatertile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoiswatertile)

<a name="uo-iswatertile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Проверяет признаки клетки по локальным данным карты.

<a name="uo-iswatertile-параметры"></a>
### Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

<a name="uo-iswatertile-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

<a name="uo-iswatertile-поведение"></a>
### Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

<a name="uo-iswatertile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-iswatertile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswatertile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoiswatertile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeiswatertile): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [English](EN-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisworldcellpassable)

<a name="uo-isworldcellpassable-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Проверяет один переход в соседнюю мировую клетку и возвращает флаг проходимости вместе с высотой.

<a name="uo-isworldcellpassable-параметры"></a>
### Параметры

- `currX` — Обязательная мировая координата X исходной клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `currY` — Обязательная мировая координата Y исходной клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `currZ` — Обязательная исходная высота −128..127. Это высота мира, не номер этажа. Недопустимая высота отклоняется, не обрезается.
- `destX` — Обязательная мировая координата X целевой клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `destY` — Обязательная мировая координата Y целевой клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `destZ` — Обязательный входной запасной Z, обычно CurrZ. Это не var: переменная не меняется и не задаёт требуемый этаж. Рассчитанную высоту читайте из результата [1]. Этот bridge всегда возвращает свою высоту; аргумент нужен для совместимости с формой Pascal.
- `worldNum` — Обязательный номер карты: UO.WorldNum(). Проверяется только текущая карта с известными размерами; другая карта не загружается.

<a name="uo-isworldcellpassable-возвращает"></a>
### Возвращает

Array из двух int: [0] — проходимость, 1 (условие выполнено), 0 (условие не выполнено); [1] — рассчитанная Z. Только первый элемент логический. Сам массив нельзя сравнивать с true. Высота 0/отрицательная допустима; при [0]=0 высота не доказывает достижимость. Отклонение аргументов возвращает [0, CurrZ].

<a name="uo-isworldcellpassable-поведение"></a>
### Поведение

- Нет движения, открытия дверей, прицела или сетевых пакетов. Читается имеющаяся локальная геометрия; сервер может позднее отклонить шаг. Два запроса могут увидеть разное состояние.
- Принимается соседняя клетка (разница X/Y не больше 1). Более далёкая цель, выход за карту, отсутствие персонажа/карты и IsDestroyed дают отказ до расчёта. Для полноценного маршрута используйте GetPathArray или NewMoveXY.
- Одинаковые допустимые X/Y дают [1, CurrZ] без проверки коллизий: шаг не нужен. Это не проверка возможности уйти с клетки. Состояние персонажа и действующие правила Pathfinder влияют на соседний шаг; без загруженной геометрии он может быть отклонён.

<a name="uo-isworldcellpassable-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isworldcellpassable-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1-проверить-клетку-к-востоку--прямой-скрипт"></a>
#### 1. Проверить клетку к востоку — прямой скрипт

**Параметры и ход выполнения:**

- x/y/z — исходная позиция, x+1/y — соседняя клетка, шестой параметр z — запасной Z, последний — текущая карта. result[0] проверяется до использования result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-2-прочитать-z-без-изменения-входного-аргумента--функция-сценария"></a>
#### 2. Прочитать Z без изменения входного аргумента — функция сценария

**Параметры и ход выполнения:**

- proposedZ остаётся 0 после вызова. targetZ берётся из result[1], а не из аргумента. При отказе пример не делает выводов о высоте.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-3-полная-функция-iscellopen--класс-сценария"></a>
#### 3. Полная функция IsCellOpen — класс сценария

**Параметры и ход выполнения:**

- Полный помощник ниже Main принимает исходные X/Y/Z, целевые X/Y и карту. Он добавляет обязательный шестой аргумент и возвращает только int 1/0, а не массив. Поэтому результат IsCellOpen можно сравнивать с true. Код не двигает персонажа.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isworldcellpassable-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry-Part-2#uolosoptions) · [Русский](RU-UO-Topic-world-geometry-Part-2#uolosoptions) · [English](EN-UO-Topic-world-geometry-Part-2#uolosoptions) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uolosoptions) · [Français](FR-UO-Topic-world-geometry-Part-2#uolosoptions) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uolosoptions) · [Español](ES-UO-Topic-world-geometry-Part-2#uolosoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uolosoptions) · [日本語](JA-UO-Topic-world-geometry-Part-2#uolosoptions) · [한국어](KO-UO-Topic-world-geometry-Part-2#uolosoptions)

<a name="uo-losoptions-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Читает или сохраняет локальную маску параметров LOS runtime.

<a name="uo-losoptions-параметры"></a>
### Параметры

- `value` — Необязательный int; без аргумента только чтение. В этой ветке диапазон и отдельные биты не проверяются. Младший byte (value & 0xFF) выбирает алгоритм 1..4; другие значения младшего byte в CheckLosCell используют алгоритм 3. Алгоритмы 1/2 блокируют Wall и Impassable, 3 дополнительно NoShoot, а 4 включает NoShoot только с 0x200 и пропускает препятствия Window только с 0x400. Бит 0x100 дополнительно проверяет обе боковые клетки каждого диагонального шага луча при любом выбранном алгоритме. value=0 отключает дополнительные CheckLosCell/диагональные проверки, но BadLocations и CheckWorldStep остаются. Например 4+0x100+0x200+0x400 выбирает custom с тремя флагами; setter сохраняет исходный int, не нормализованный алгоритм.

<a name="uo-losoptions-возвращает"></a>
### Возвращает

int — state.LosOptions после возможной записи. Это код/маска параметров, не bool и не результат проверки видимости.

<a name="uo-losoptions-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility присваивает state.LosOptions при наличии аргумента и возвращает это же поле. Вызов не выполняет CheckLOS и не проверяет стены.
- Настройка принадлежит runtime. Она не гарантирует серверную видимость и не является способом перемещения через препятствия.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.
- Младший byte (value & 0xFF) выбирает алгоритм 1..4; другие значения младшего byte в CheckLosCell используют алгоритм 3. Алгоритмы 1/2 блокируют Wall и Impassable, 3 дополнительно NoShoot, а 4 включает NoShoot только с 0x200 и пропускает препятствия Window только с 0x400. Бит 0x100 дополнительно проверяет обе боковые клетки каждого диагонального шага луча при любом выбранном алгоритме. value=0 отключает дополнительные CheckLosCell/диагональные проверки, но BadLocations и CheckWorldStep остаются. Например 4+0x100+0x200+0x400 выбирает custom с тремя флагами; setter сохраняет исходный int, не нормализованный алгоритм.
- Луч ненулевой длины читает только текущую загруженную _world.Map/World.Map: через CheckWorldStep нужны WorldNum == _world.MapIndex и живой Player.Pathfinder. Другой facet не загружается и не запрашивается; нет карты/персонажа/pathfinder либо шаг недоступен — 0. Исключение одинаковых X/Y пропускает весь цикл клеток: при X/Y в 0..65535, WorldNum в 0..255 и abs(Zfrom-Zto)<=20 возвращает 1 даже без загруженной карты или с другим номером карты. Это не доказательство геометрии или достижимости. Результат локальный, не решение LOS сервера.
- CheckLosCell обходит загруженные Land/Static/Multi/Item одной клетки. Impassable Land блокирует при abs(rayZ-land.Z)<=20. Флаги Static/Multi/Item действуют только в диапазоне tile.Z-2 .. tile.Z+max(1,Height)+2; разрешённый custom Window пропускается до проверки Wall/Impassable/NoShoot. Луч X/Y использует Bresenham, максимум 4096 шагов; Z берётся из поверхностей CheckWorldStep, не интерполируется к Zto, конечный допуск высоты — 20.

<a name="uo-losoptions-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-losoptions-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает или сохраняет локальную маску параметров LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility присваивает state.LosOptions при наличии аргумента и возвращает это же поле. Вызов не выполняет CheckLOS и не проверяет стены.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Настройка принадлежит runtime. Она не гарантирует серверную видимость и не является способом перемещения через препятствия.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-losoptions-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry-Part-2#uoprivategettile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoprivategettile) · [English](EN-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoprivategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoprivategettile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoprivategettile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoprivategettile)

<a name="uo-privategettile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

Ищет первый graphic в заданном диапазоне в локальной клетке.

<a name="uo-privategettile-параметры"></a>
### Параметры

- `x` — int мировые координаты текущей карты.
- `y` — int мировые координаты текущей карты.
- `unknown` — Legacy-параметр int сохраняется в синтаксисе, но bridge его не использует.
- `minTile` — int включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.
- `maxTile` — int включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.

<a name="uo-privategettile-возвращает"></a>
### Возвращает

string "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена. Настоящий graphic=0 также имеет это представление.

<a name="uo-privategettile-поведение"></a>
### Поведение

- PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.
- Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

<a name="uo-privategettile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-privategettile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ищет первый graphic в заданном диапазоне в локальной клетке.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-privategettile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**Параметры:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprivategettile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeprivategettile): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [English](EN-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoreadstaticsxy)

<a name="uo-readstaticsxy-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ReadStaticsXY(object? x, object? y, object? worldNum);
```

Читает плоские static-записи текущей карты в клетке.

<a name="uo-readstaticsxy-параметры"></a>
### Параметры

- `x` — int мировые координаты клетки.
- `y` — int мировые координаты клетки.
- `worldNum` — int номер текущей карты. Другая карта не подгружается и даёт пустой массив.

<a name="uo-readstaticsxy-возвращает"></a>
### Возвращает

Array int, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение WorldNum — пустой массив.

<a name="uo-readstaticsxy-поведение"></a>
### Поведение

- Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.
- Количество записей = ArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.

<a name="uo-readstaticsxy-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-readstaticsxy-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает плоские static-записи текущей карты в клетке.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Количество записей = ArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-readstaticsxy-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-readstaticsxy-uoreadstaticsxyx-y-worldnum--uoreadstaticsxyanyanyany"></a>
#### `UO.ReadStaticsXY(x, y, worldNum)` — `UO.ReadStaticsXY(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removeuserstatic"></a>
## UO.RemoveUserStatic

[Українська](UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [English](EN-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Français](FR-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Español](ES-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoremoveuserstatic)

<a name="uo-removeuserstatic-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

Удаляет пользовательскую static-запись по ID.

<a name="uo-removeuserstatic-параметры"></a>
### Параметры

- `id` — int ID, возвращённый AddUserStatic; не graphic/type.

<a name="uo-removeuserstatic-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — запись была и удалена, 0 — ID отсутствовал.

<a name="uo-removeuserstatic-поведение"></a>
### Поведение

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.
- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-removeuserstatic-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-removeuserstatic-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-removeuserstatic-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет пользовательскую static-запись по ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="uo-removeuserstatic-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removeuserstatic-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removeuserstatic-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**Параметры:** `id` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeremoveuserstatic): `bridge.RemoveUserStatic(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userstaticexists"></a>
## UO.UserStaticExists

[Українська](UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Русский](RU-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [English](EN-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Français](FR-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Español](ES-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [日本語](JA-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [한국어](KO-UO-Topic-world-geometry-Part-2#uouserstaticexists)

<a name="uo-userstaticexists-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.UserStaticExists(object? id);
```

Проверяет наличие ID в пользовательских static-записях.

<a name="uo-userstaticexists-параметры"></a>
### Параметры

- `id` — int ID AddUserStatic; не graphic/type и не serial.

<a name="uo-userstaticexists-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

<a name="uo-userstaticexists-поведение"></a>
### Поведение

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-userstaticexists-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-userstaticexists-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="uo-userstaticexists-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет наличие ID в пользовательских static-записях.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="uo-userstaticexists-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userstaticexists-3-полная-вспомогательная-функция--класс-сценария"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userstaticexists-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuouserstaticexists).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-worldnum"></a>
## UO.WorldNum

[Українська](UO-Topic-world-geometry-Part-2#uoworldnum) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoworldnum) · [English](EN-UO-Topic-world-geometry-Part-2#uoworldnum) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoworldnum) · [Français](FR-UO-Topic-world-geometry-Part-2#uoworldnum) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoworldnum) · [Español](ES-UO-Topic-world-geometry-Part-2#uoworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoworldnum) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoworldnum) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoworldnum)

<a name="uo-worldnum-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.WorldNum();
```

Читает номер текущей карты из модели клиента.

<a name="uo-worldnum-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-worldnum-возвращает"></a>
### Возвращает

int — индекс текущей карты клиента, обычно 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Пользовательский сервер может использовать иной набор карт. 0 — полноценная карта, не признак ошибки.

<a name="uo-worldnum-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-worldnum-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-worldnum-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-worldnum-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Номер текущей карты сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="uo-worldnum-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Номер текущей карты используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-worldnum-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: номер текущей карты. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-worldnum-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-worldnum-uoworldnum--uoworldnum"></a>
#### `UO.WorldNum()` — `UO.WorldNum()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-x"></a>
## UO.X

[Українська](UO-Topic-world-geometry-Part-2#uox) · [Русский](RU-UO-Topic-world-geometry-Part-2#uox) · [English](EN-UO-Topic-world-geometry-Part-2#uox) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uox) · [Français](FR-UO-Topic-world-geometry-Part-2#uox) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uox) · [Español](ES-UO-Topic-world-geometry-Part-2#uox) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uox) · [日本語](JA-UO-Topic-world-geometry-Part-2#uox) · [한국어](KO-UO-Topic-world-geometry-Part-2#uox)

<a name="uo-x-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.X();
```

Читает координату X из модели клиента.

<a name="uo-x-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-x-возвращает"></a>
### Возвращает

int — координата X загруженного объекта. У персонажа/предмета мира это мировая клетка, у предмета в сумке — координата внутри контейнера. Неизвестный объект даёт 0, но X=0 также допустим.

<a name="uo-x-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-x-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-x-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="uo-x-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Координату x сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="uo-x-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Координату x используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-x-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: координату X. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-x-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-x-uox--uox"></a>
#### `UO.X()` — `UO.X()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-x).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-y"></a>
## UO.Y

[Українська](UO-Topic-world-geometry-Part-2#uoy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoy) · [English](EN-UO-Topic-world-geometry-Part-2#uoy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoy)

<a name="uo-y-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Y();
```

Читает координату Y из модели клиента.

<a name="uo-y-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-y-возвращает"></a>
### Возвращает

int — координата Y загруженного объекта. У персонажа/предмета мира это мировая клетка, у предмета в сумке — позиция внутри контейнера. Неизвестный объект даёт 0.

<a name="uo-y-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-y-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-y-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="uo-y-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Координату y сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="uo-y-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Координату y используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-y-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: координату Y. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-y-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-y-uoy--uoy"></a>
#### `UO.Y()` — `UO.Y()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-y).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-z"></a>
## UO.Z

[Українська](UO-Topic-world-geometry-Part-2#uoz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoz) · [English](EN-UO-Topic-world-geometry-Part-2#uoz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoz) · [Français](FR-UO-Topic-world-geometry-Part-2#uoz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoz) · [Español](ES-UO-Topic-world-geometry-Part-2#uoz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoz)

<a name="uo-z-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Z();
```

Читает высоту Z из модели клиента.

<a name="uo-z-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-z-возвращает"></a>
### Возвращает

int — высота объекта в единицах мира, обычно -128..127. Это не номер этажа и не слой экипировки. 0 может быть реальной высотой или результатом отсутствия объекта.

<a name="uo-z-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-z-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-z-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="uo-z-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Высоту z сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="uo-z-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Высоту z используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-z-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: высоту Z. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-z-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-z-uoz--uoz"></a>
#### `UO.Z()` — `UO.Z()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-z).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
