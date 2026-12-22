# Команды UO 22

<a name="entry-api-uo-lasttargetx"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargetx) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargetx) · [English](EN-UO-Commands-17#entry-api-uo-lasttargetx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargetx) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargetx) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargetx) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargetx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargetx) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargetx)

<a name="entry-api-uo-lasttargetx-uolasttargetx"></a>
## UO.LastTargetX

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lasttargetx-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastTargetX();
```

Читает координату X, сохранённую при выборе последней цели.

<a name="entry-api-uo-lasttargetx-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lasttargetx-возвращает"></a>
### Возвращает

int — сохранённая координата X, не пиксель экрана. До выбора/после Clear или для неизвестного объекта — 0; реальная координата 0 тоже допустима. Не является bool. Для земли/статики работает и при LastTarget()=0.

<a name="entry-api-uo-lasttargetx-поведение"></a>
### Поведение

- Без параметров. Не включает прицел, не выбирает новую цель, не атакует и не отправляет пакеты. LastTarget отличается от LastAttack и LastStatus. Обычный выбор self не заменяет последнюю цель; явный ClientMarkChar может изменить её.
- При SetEntity сохраняются известные Entity.X/Y; для предмета в контейнере это могут быть координаты содержимого. SetLand/SetStatic сохраняют мировые X/Y выбранной точки. Последующее движение/удаление объекта не меняет сохранённые координаты. Для актуальной позиции используйте GetX/GetY(serial).
- Clear и World.Clear сбрасывают запись, в том числе когда скрипты сохраняются. Неизвестный serial в явной установке не наследует прежние X/Y: они становятся 0. Это не гарантирует существование цели на сервере.
- Чтение serial и X/Y отдельными командами не атомарно. Для цели-объекта LastTile сохраняет сетевые X/Y=65535; это не сохранённая позиция объекта. Для земли/статики LastTile(1)/(2) читают выбранные X/Y. lasttarget без скобок — встроенное живое значение, если не перекрыто переменной.
- World.Clear вызывает ClearWorldState: сбрасывает активный прицел/callback, сохранённую цель и пакет повтора. Обычный Reset сохраняет историю. Внутренний TargetLast посылает сохранённый пакет только для активного серверного прицела; без истории или для локального callback ничего не посылает и сохраняет прицел. Активный клиентский callback один раз получает null как отмену: ClientTargetResponsePresent становится 1 при пустом ответе. Завершённый выбор повторно не уведомляется.

<a name="entry-api-uo-lasttargetx-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lasttargetx-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargetx-1-прочитать-сохранённое-значение--прямой-скрипт"></a>
#### 1. Прочитать сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value — единственный результат команды; HEX показывает ID, Convert.ToString — координату. Вызов ничего не выбирает.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargetx-2-сравнить-сохранённую-и-текущую-позицию--функция-сценария"></a>
#### 2. Сравнить сохранённую и текущую позицию — функция сценария

**Параметры и ход выполнения:**

- id — сохранённый serial. Exists проверяет наличие объекта перед GetX/GetY. Сохранённые координаты и текущие могут различаться. При serial=0 пример печатает выбранную точку, но сама 0 не доказывает, что точка была выбрана.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargetx-3-полный-помощник-readtargetvalue--класс-сценария"></a>
#### 3. Полный помощник ReadTargetValue — класс сценария

**Параметры и ход выполнения:**

- minimum/maximum задают допустимый диапазон результата помощника, не параметры API. Помощник полностью определён; -1 — его собственный признак выхода за диапазон. Для ID проверка вместо диапазона сохраняет любой ненулевой serial, включая старший бит.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargetx-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](RU-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargety"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargety) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargety) · [English](EN-UO-Commands-17#entry-api-uo-lasttargety) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargety) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargety) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargety) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargety) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargety) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargety)

<a name="entry-api-uo-lasttargety-uolasttargety"></a>
## UO.LastTargetY

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lasttargety-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastTargetY();
```

Читает координату Y, сохранённую при выборе последней цели.

<a name="entry-api-uo-lasttargety-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lasttargety-возвращает"></a>
### Возвращает

int — сохранённая координата Y, не пиксель экрана. До выбора/после Clear или для неизвестного объекта — 0; реальная координата 0 тоже допустима. Не является bool. Для земли/статики работает и при LastTarget()=0.

<a name="entry-api-uo-lasttargety-поведение"></a>
### Поведение

- Без параметров. Не включает прицел, не выбирает новую цель, не атакует и не отправляет пакеты. LastTarget отличается от LastAttack и LastStatus. Обычный выбор self не заменяет последнюю цель; явный ClientMarkChar может изменить её.
- При SetEntity сохраняются известные Entity.X/Y; для предмета в контейнере это могут быть координаты содержимого. SetLand/SetStatic сохраняют мировые X/Y выбранной точки. Последующее движение/удаление объекта не меняет сохранённые координаты. Для актуальной позиции используйте GetX/GetY(serial).
- Clear и World.Clear сбрасывают запись, в том числе когда скрипты сохраняются. Неизвестный serial в явной установке не наследует прежние X/Y: они становятся 0. Это не гарантирует существование цели на сервере.
- Чтение serial и X/Y отдельными командами не атомарно. Для цели-объекта LastTile сохраняет сетевые X/Y=65535; это не сохранённая позиция объекта. Для земли/статики LastTile(1)/(2) читают выбранные X/Y. lasttarget без скобок — встроенное живое значение, если не перекрыто переменной.
- World.Clear вызывает ClearWorldState: сбрасывает активный прицел/callback, сохранённую цель и пакет повтора. Обычный Reset сохраняет историю. Внутренний TargetLast посылает сохранённый пакет только для активного серверного прицела; без истории или для локального callback ничего не посылает и сохраняет прицел. Активный клиентский callback один раз получает null как отмену: ClientTargetResponsePresent становится 1 при пустом ответе. Завершённый выбор повторно не уведомляется.

<a name="entry-api-uo-lasttargety-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lasttargety-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargety-1-прочитать-сохранённое-значение--прямой-скрипт"></a>
#### 1. Прочитать сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value — единственный результат команды; HEX показывает ID, Convert.ToString — координату. Вызов ничего не выбирает.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargety-2-сравнить-сохранённую-и-текущую-позицию--функция-сценария"></a>
#### 2. Сравнить сохранённую и текущую позицию — функция сценария

**Параметры и ход выполнения:**

- id — сохранённый serial. Exists проверяет наличие объекта перед GetX/GetY. Сохранённые координаты и текущие могут различаться. При serial=0 пример печатает выбранную точку, но сама 0 не доказывает, что точка была выбрана.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargety-3-полный-помощник-readtargetvalue--класс-сценария"></a>
#### 3. Полный помощник ReadTargetValue — класс сценария

**Параметры и ход выполнения:**

- minimum/maximum задают допустимый диапазон результата помощника, не параметры API. Помощник полностью определён; -1 — его собственный признак выхода за диапазон. Для ID проверка вместо диапазона сохраняет любой ненулевой serial, включая старший бит.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargety-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](RU-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttile"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttile) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttile) · [English](EN-UO-Commands-17#entry-api-uo-lasttile) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttile) · [Français](FR-UO-Commands-18#entry-api-uo-lasttile) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttile) · [Español](ES-UO-Commands-18#entry-api-uo-lasttile) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttile) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttile)

<a name="entry-api-uo-lasttile-uolasttile"></a>
## UO.LastTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lasttile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Читает сохранённую последнюю tile-цель.

<a name="entry-api-uo-lasttile-параметры"></a>
### Параметры

- `index` — Необязательный int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Вне диапазона — 0. Без индекса возвращается строка всей записи.

<a name="entry-api-uo-lasttile-возвращает"></a>
### Возвращает

Без аргументов string "graphic X Y Z" с десятичными полями; с index — int одного поля. Отсутствующая/короткая запись дополняется нулями.

<a name="entry-api-uo-lasttile-поведение"></a>
### Поведение

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.
- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

<a name="entry-api-uo-lasttile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lasttile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую последнюю tile-цель.

```csharp
UO.Print(UO.LastTile());
```

<a name="entry-api-uo-lasttile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="entry-api-uo-lasttile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](RU-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](RU-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](RU-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="entry-api-uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Параметры:** `index` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](RU-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](RU-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-launch-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-параметры"></a>
### Параметры

- `file` — Обязательный путь/имя программы или документа; преобразуется в текст, крайние пробелы удаляются. Пустое значение даёт 0 и сообщение об ошибке. Для точного выбора программы используйте полный путь; внешние кавычки к самому file добавлять не нужно.
- `workingDirectory` — Необязательная рабочая папка процесса. При пропуске или пустой строке берётся папка текущего скрипта. Если у runtime нет такой папки, bridge использует текущую рабочую папку клиента. Это не всегда папка игры или EXE клиента.
- `hidden` — Необязательное логическое значение, по умолчанию false. true отключает открытие через оболочку ОС и запрашивает запуск без окна консоли; нужен исполняемый файл. false разрешает ассоциации документов. Сама GUI-программа всё равно может показать своё окно.

<a name="entry-api-uo-launch-возвращает"></a>
### Возвращает

int: 1 (true), если Process.Start вернул объект процесса; иначе 0 (false). В C# проверяйте result == 1 либо result != 0; int нельзя напрямую сравнивать с true. Это не PID, не код завершения и не подтверждение выполнения работы. При исключении выводится ошибка и возвращается 0. При открытии документа через уже работающую программу ОС иногда не возвращает новый процесс: 0 в таком случае не доказывает, что документ не открылся.

<a name="entry-api-uo-launch-поведение"></a>
### Поведение

- Допустимы только перегрузки от одного до четырёх аргументов в указанном порядке. Чтобы задать hidden и оставить рабочую папку по умолчанию, передайте пустую строку третьим аргументом. Преобразования file/parameters/workingDirectory в текст не проверяют существование файла заранее.
- Папка по умолчанию определяется текущим исполняемым скриптом. При hidden=true относительный путь программы сначала проверяется относительно workingDirectory. Поиск неполного имени ОС и ассоциации зависят от системы; полный путь устраняет неоднозначность. Если рабочая папка или программа недоступны, запуск может завершиться ошибкой.
- Внешний процесс работает независимо. Launch не ждёт его завершения, не читает stdout/stderr и не завершает его при остановке скрипта. true для hidden — запрос способа запуска, а не гарантия невидимости любых окон. Объект Process после запроса освобождается; сама запущенная программа продолжает работать.

<a name="entry-api-uo-launch-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-launch-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1-открыть-готовый-отчёт-о-добыче--прямой-скрипт"></a>
#### 1. Открыть готовый отчёт о добыче — прямой скрипт

**Параметры и ход выполнения:**

- Положите существующий loot-report.txt рядом со скриптом. ОС открывает его приложением, назначенным для .txt. Main возвращает результат запроса Launch, а не содержимое отчёта и не подтверждение его прочтения.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2-передать-редактору-путь-с-пробелами--функция-сценария"></a>
#### 2. Передать редактору путь с пробелами — функция сценария

**Параметры и ход выполнения:**

- Папка и отчёт должны существовать; замените их своими. Chr(34) заключает полный путь отчёта в двойные кавычки внутри arguments. notepad.exe должен быть доступен системе. false разрешает обычное окно редактора.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3-подготовить-список-локальных-журналов-без-окна-консоли--класс-сценария"></a>
#### 3. Подготовить список локальных журналов без окна консоли — класс сценария

**Параметры и ход выполнения:**

- Пример для Windows запускает встроенную cmd.exe. В папке скрипта создаётся или перезаписывается log-files.txt со списком *.log. Пустой третий аргумент сохраняет папку скрипта, true скрывает консоль. true из Main означает только запуск: файл может быть ещё не готов, а отсутствие *.log или ошибка утилиты не меняют уже полученный результат Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**Параметры:** `file` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](RU-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](RU-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**Параметры:** `file` (Any), `parameters` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](RU-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](RU-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**Параметры:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](RU-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](RU-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**Параметры:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](RU-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](RU-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-life-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.Life();
```

Читает текущее здоровье из локальной модели.

<a name="entry-api-uo-life-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-life-возвращает"></a>
### Возвращает

int — значение поля Hits, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="entry-api-uo-life-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="entry-api-uo-life-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-life-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-life-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- У этого имени нет формы с ID. ReadValue без параметров читает self; два вызова разделены UO.Wait(1000). Сравнение двух снимков может пропустить промежуточные изменения.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-light-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Light();
void UO.Light(object? value);
```

Локально задаёт общую освещённость клиента.

<a name="entry-api-uo-light-параметры"></a>
### Параметры

- `value` — Необязательное целое: 0..30, ограничивается до этого диапазона. Форма без аргументов использует 0; это запись, не чтение.

<a name="entry-api-uo-light-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-light-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias передаёт Arg(0), где отсутствующий аргумент равен 0. SetLight присваивает Light.Overall и Light.RealOverall ограниченное значение byte.
- Не меняет освещённость у других игроков и не запрашивает её у сервера. Следующий серверный пакет освещения может заменить значение.

<a name="entry-api-uo-light-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-light-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Локально задаёт общую освещённость клиента.

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias передаёт Arg(0), где отсутствующий аргумент равен 0. SetLight присваивает Light.Overall и Light.RealOverall ограниченное значение byte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не меняет освещённость у других игроков и не запрашивает её у сервера. Следующий серверный пакет освещения может заменить значение.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](RU-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Параметры:** `value` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](RU-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linecount"></a>

[Українська](UO-Commands-22#entry-api-uo-linecount) · [Русский](RU-UO-Commands-22#entry-api-uo-linecount) · [English](EN-UO-Commands-17#entry-api-uo-linecount) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linecount) · [Français](FR-UO-Commands-18#entry-api-uo-linecount) · [Italiano](IT-UO-Commands-18#entry-api-uo-linecount) · [Español](ES-UO-Commands-18#entry-api-uo-linecount) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linecount) · [日本語](JA-UO-Commands-20#entry-api-uo-linecount) · [한국어](KO-UO-Commands-19#entry-api-uo-linecount)

<a name="entry-api-uo-linecount-uolinecount"></a>
## UO.LineCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linecount-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineCount();
```

Читает количество подходящих строк последнего поиска.

<a name="entry-api-uo-linecount-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linecount-возвращает"></a>
### Возвращает

int — число совпавших записей в последней проверенной области. 0 при отсутствии совпадений; при newestOnly=true не больше 1. Это не число строк всего журнала, не число вхождений подстроки в одном сообщении и не позиция найденного текста.

<a name="entry-api-uo-linecount-поведение"></a>
### Поведение

- Поиск учитывает лимит, время, serial, hue и одноаргументный SetJournalLine. Прямое Journal/GetJournal не пересчитывает счётчик. Очистка сбрасывает его. Счётчик принадлежит мосту текущего скрипта.

<a name="entry-api-uo-linecount-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linecount-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineCount();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linecount-1-все-совпадения--прямой-скрипт"></a>
#### 1. Все совпадения — прямой скрипт

**Параметры и ход выполнения:**

- Поиск без лимита и регистра. Считаются строки, а не количество ore внутри строки.
- result — позиция плюс 1; matches — отдельное количество.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

<a name="entry-api-uo-linecount-2-совпадения-среди-последних-десяти-строк--функция-сценария"></a>
#### 2. Совпадения среди последних десяти строк — функция сценария

**Параметры и ход выполнения:**

- 10 — максимум проверяемых строк; регистр учитывается.
- Количество может быть от 0 до 10, даже если более старых совпадений намного больше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

<a name="entry-api-uo-linecount-3-поиск-с-ранним-завершением--класс-сценария"></a>
#### 3. Поиск с ранним завершением — класс сценария

**Параметры и ход выполнения:**

- serial/color=-1, время=0/0 — фильтры отключены. true останавливает поиск на первой подходящей строке.
- checkedMatches равен 0 или 1 и не показывает общее число совпадений во всём журнале.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linecount-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linecount-uolinecount--uolinecount"></a>
#### `UO.LineCount()` — `UO.LineCount()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-72b8d5fc64d5e7f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](RU-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineid"></a>

[Українська](UO-Commands-22#entry-api-uo-lineid) · [Русский](RU-UO-Commands-22#entry-api-uo-lineid) · [English](EN-UO-Commands-17#entry-api-uo-lineid) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineid) · [Français](FR-UO-Commands-18#entry-api-uo-lineid) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineid) · [Español](ES-UO-Commands-18#entry-api-uo-lineid) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineid) · [日本語](JA-UO-Commands-20#entry-api-uo-lineid) · [한국어](KO-UO-Commands-19#entry-api-uo-lineid)

<a name="entry-api-uo-lineid-uolineid"></a>
## UO.LineID

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lineid-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineID();
```

Возвращает числовой serial автора выбранной записи журнала.

<a name="entry-api-uo-lineid-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lineid-возвращает"></a>
### Возвращает

int — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число из-за signed int; GetFoundedTextSerial сохраняет полное hex-представление. Это не graphic/type.

<a name="entry-api-uo-lineid-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-lineid-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lineid-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineid-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — 32-битный serial автора. Без выбора — 0. Старший бит может дать отрицательное число из-за signed int; GetFoundedTextSerial сохраняет полное hex-представление. Это не graphic/type.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineid-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lineid-uolineid--uolineid"></a>
#### `UO.LineID()` — `UO.LineID()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-bb547dc37a78e6a8).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineindex"></a>

[Українська](UO-Commands-22#entry-api-uo-lineindex) · [Русский](RU-UO-Commands-22#entry-api-uo-lineindex) · [English](EN-UO-Commands-17#entry-api-uo-lineindex) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineindex) · [Français](FR-UO-Commands-19#entry-api-uo-lineindex) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineindex) · [Español](ES-UO-Commands-18#entry-api-uo-lineindex) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineindex) · [日本語](JA-UO-Commands-20#entry-api-uo-lineindex) · [한국어](KO-UO-Commands-19#entry-api-uo-lineindex)

<a name="entry-api-uo-lineindex-uolineindex"></a>
## UO.LineIndex

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lineindex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineIndex();
```

Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.

<a name="entry-api-uo-lineindex-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lineindex-возвращает"></a>
### Возвращает

int — текущий индекс от 0 (самая новая строка). -1 означает, что выбора нет либо выбранная запись уже удалена/вытеснена. Это не результат InJournal: из индекса не нужно вычитать 1.

<a name="entry-api-uo-lineindex-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Индекс пересчитывается по идентичности записи. Новые сообщения увеличивают его. Старый сохранённый индекс не является постоянным ID; для текста безопаснее GetFoundedText.

<a name="entry-api-uo-lineindex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lineindex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineIndex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineindex-1-индекс-найденной-записи--прямой-скрипт"></a>
#### 1. Индекс найденной записи — прямой скрипт

**Параметры и ход выполнения:**

- Getter без аргументов читает выбор текущего скрипта. 0 — новая строка, -1 — нет строки в текущем буфере.
- Текст берётся из сохранённой записи, чтобы новые сообщения не подменили его.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-2-проверить-прямое-чтение--функция-сценария"></a>
#### 2. Проверить прямое чтение — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает последнюю запись; проверка исключает пустой журнал.
- Пустой text допускается у действующей записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-3-обновить-индекс-после-ожидания--класс-сценария"></a>
#### 3. Обновить индекс после ожидания — класс сценария

**Параметры и ход выполнения:**

- Ожидание 100 мс позволяет прийти новым сообщениям. after заново находит ту же запись.
- after может увеличиться или стать -1 при удалении; GetFoundedText всё ещё содержит сохранённый текст.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineindex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lineindex-uolineindex--uolineindex"></a>
#### `UO.LineIndex()` — `UO.LineIndex()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e2d002807cd83e19).
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](RU-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linemsgtype"></a>

[Українська](UO-Commands-22#entry-api-uo-linemsgtype) · [Русский](RU-UO-Commands-22#entry-api-uo-linemsgtype) · [English](EN-UO-Commands-17#entry-api-uo-linemsgtype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linemsgtype) · [Français](FR-UO-Commands-19#entry-api-uo-linemsgtype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linemsgtype) · [Español](ES-UO-Commands-18#entry-api-uo-linemsgtype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linemsgtype) · [日本語](JA-UO-Commands-20#entry-api-uo-linemsgtype) · [한국어](KO-UO-Commands-19#entry-api-uo-linemsgtype)

<a name="entry-api-uo-linemsgtype-uolinemsgtype"></a>
## UO.LineMsgType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linemsgtype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineMsgType();
```

Возвращает тип сетевого сообщения выбранной записи журнала.

<a name="entry-api-uo-linemsgtype-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linemsgtype-возвращает"></a>
### Возвращает

int — код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Без выбора 0. Это коды Classic UO; не заменяйте их отличающимися числами из сторонних примеров.

<a name="entry-api-uo-linemsgtype-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linemsgtype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linemsgtype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineMsgType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linemsgtype-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Без выбора 0. Это коды Classic UO; не заменяйте их отличающимися числами из сторонних примеров.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linemsgtype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linemsgtype-uolinemsgtype--uolinemsgtype"></a>
#### `UO.LineMsgType()` — `UO.LineMsgType()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a7a56a0cf5b45d41).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linename"></a>

[Українська](UO-Commands-22#entry-api-uo-linename) · [Русский](RU-UO-Commands-22#entry-api-uo-linename) · [English](EN-UO-Commands-17#entry-api-uo-linename) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linename) · [Français](FR-UO-Commands-19#entry-api-uo-linename) · [Italiano](IT-UO-Commands-18#entry-api-uo-linename) · [Español](ES-UO-Commands-18#entry-api-uo-linename) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linename) · [日本語](JA-UO-Commands-20#entry-api-uo-linename) · [한국어](KO-UO-Commands-19#entry-api-uo-linename)

<a name="entry-api-uo-linename-uolinename"></a>
## UO.LineName

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linename-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineName();
```

Возвращает имя автора выбранной записи журнала.

<a name="entry-api-uo-linename-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linename-возвращает"></a>
### Возвращает

string — имя автора выбранной записи, например System или имя персонажа; пустая строка без выбора/без имени. Имя не гарантирует уникальность персонажа.

<a name="entry-api-uo-linename-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linename-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linename-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linename-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- string — имя автора выбранной записи, например System или имя персонажа; пустая строка без выбора/без имени. Имя не гарантирует уникальность персонажа.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linename-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linename-uolinename--uolinename"></a>
#### `UO.LineName()` — `UO.LineName()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-593d5eb131733ee0).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextcolor"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextcolor) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextcolor) · [English](EN-UO-Commands-17#entry-api-uo-linetextcolor) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextcolor) · [Français](FR-UO-Commands-19#entry-api-uo-linetextcolor) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextcolor) · [Español](ES-UO-Commands-18#entry-api-uo-linetextcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextcolor) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextcolor) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextcolor)

<a name="entry-api-uo-linetextcolor-uolinetextcolor"></a>
## UO.LineTextColor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linetextcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineTextColor();
```

Возвращает числовой цвет выбранной записи журнала.

<a name="entry-api-uo-linetextcolor-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linetextcolor-возвращает"></a>
### Возвращает

int — UO hue выбранной записи (0…65535); без выбора 0. Ноль допустим как цвет. Это не RGB и не ID автора.

<a name="entry-api-uo-linetextcolor-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linetextcolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linetextcolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineTextColor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextcolor-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — UO hue выбранной записи (0…65535); без выбора 0. Ноль допустим как цвет. Это не RGB и не ID автора.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextcolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linetextcolor-uolinetextcolor--uolinetextcolor"></a>
#### `UO.LineTextColor()` — `UO.LineTextColor()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#helper-6d0780633fdeb8be).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextfont"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextfont) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextfont) · [English](EN-UO-Commands-17#entry-api-uo-linetextfont) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextfont) · [Français](FR-UO-Commands-19#entry-api-uo-linetextfont) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextfont) · [Español](ES-UO-Commands-18#entry-api-uo-linetextfont) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextfont) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextfont) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextfont)

<a name="entry-api-uo-linetextfont-uolinetextfont"></a>
## UO.LineTextFont

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linetextfont-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineTextFont();
```

Возвращает шрифт выбранной записи журнала.

<a name="entry-api-uo-linetextfont-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linetextfont-возвращает"></a>
### Возвращает

int — UO font ID выбранной записи (0…255 в клиенте); без выбора 0. Это ID игрового шрифта, не размер шрифта IDE.

<a name="entry-api-uo-linetextfont-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linetextfont-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linetextfont-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineTextFont();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextfont-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — UO font ID выбранной записи (0…255 в клиенте); без выбора 0. Это ID игрового шрифта, не размер шрифта IDE.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextFont();
    UO.Print("Font ID: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextFont();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextFont();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextfont-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linetextfont-uolinetextfont--uolinetextfont"></a>
#### `UO.LineTextFont()` — `UO.LineTextFont()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-8a3e7a99e0656c67).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetime"></a>

[Українська](UO-Commands-22#entry-api-uo-linetime) · [Русский](RU-UO-Commands-22#entry-api-uo-linetime) · [English](EN-UO-Commands-17#entry-api-uo-linetime) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetime) · [Français](FR-UO-Commands-19#entry-api-uo-linetime) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetime) · [Español](ES-UO-Commands-18#entry-api-uo-linetime) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetime) · [日本語](JA-UO-Commands-20#entry-api-uo-linetime) · [한국어](KO-UO-Commands-19#entry-api-uo-linetime)

<a name="entry-api-uo-linetime-uolinetime"></a>
## UO.LineTime

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linetime-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineTime();
```

Возвращает календарную метку времени выбранной записи журнала.

<a name="entry-api-uo-linetime-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linetime-возвращает"></a>
### Возвращает

double — OLE Automation Date, число дней от 30.12.1899, дробная часть задаёт время суток. Без выбора 0. Это не миллисекунды Now() и не целый Unix timestamp. Разность двух таких меток умножается на 86400000 для миллисекунд.

<a name="entry-api-uo-linetime-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linetime-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linetime-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetime-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- double — OLE Automation Date, число дней от 30.12.1899, дробная часть задаёт время суток. Без выбора 0. Это не миллисекунды Now() и не целый Unix timestamp. Разность двух таких меток умножается на 86400000 для миллисекунд.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTime();
    UO.Print("OLE date: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTime();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTime();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetime-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linetime-uolinetime--uolinetime"></a>
#### `UO.LineTime()` — `UO.LineTime()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-0255997a1657c575).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetype"></a>

[Українська](UO-Commands-22#entry-api-uo-linetype) · [Русский](RU-UO-Commands-22#entry-api-uo-linetype) · [English](EN-UO-Commands-17#entry-api-uo-linetype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetype) · [Français](FR-UO-Commands-19#entry-api-uo-linetype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetype) · [Español](ES-UO-Commands-18#entry-api-uo-linetype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetype) · [日本語](JA-UO-Commands-20#entry-api-uo-linetype) · [한국어](KO-UO-Commands-19#entry-api-uo-linetype)

<a name="entry-api-uo-linetype-uolinetype"></a>
## UO.LineType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-linetype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LineType();
```

Возвращает категорию текста выбранной записи журнала.

<a name="entry-api-uo-linetype-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-linetype-возвращает"></a>
### Возвращает

int — категория TextType клиента: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без выбора 0. Это категория отображения, не serial, не graphic и не MessageType.

<a name="entry-api-uo-linetype-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.

<a name="entry-api-uo-linetype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-linetype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LineType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetype-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — категория TextType клиента: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без выбора 0. Это категория отображения, не serial, не graphic и не MessageType.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineType();
    UO.Print("Text category: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-linetype-uolinetype--uolinetype"></a>
#### `UO.LineType()` — `UO.LineType()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-96546328b6a7f779).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-loadhotkeys"></a>

[Українська](UO-Commands-22#entry-api-uo-loadhotkeys) · [Русский](RU-UO-Commands-22#entry-api-uo-loadhotkeys) · [English](EN-UO-Commands-17#entry-api-uo-loadhotkeys) · [Deutsch](DE-UO-Commands-18#entry-api-uo-loadhotkeys) · [Français](FR-UO-Commands-19#entry-api-uo-loadhotkeys) · [Italiano](IT-UO-Commands-18#entry-api-uo-loadhotkeys) · [Español](ES-UO-Commands-18#entry-api-uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-loadhotkeys) · [日本語](JA-UO-Commands-20#entry-api-uo-loadhotkeys) · [한국어](KO-UO-Commands-19#entry-api-uo-loadhotkeys)

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys"></a>
## UO.LoadHotkeys

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-loadhotkeys-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.LoadHotkeys();
```

Загружает сохранённые макросы и горячие клавиши.

<a name="entry-api-uo-loadhotkeys-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-loadhotkeys-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-loadhotkeys-поведение"></a>
### Поведение

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="entry-api-uo-loadhotkeys-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-loadhotkeys-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Загружает сохранённые макросы и горячие клавиши.

```csharp
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="entry-api-uo-loadhotkeys-3-полная-вспомогательная-функция--класс-сценария"></a>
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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-loadhotkeys-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](RU-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lowjournal"></a>

[Українська](UO-Commands-22#entry-api-uo-lowjournal) · [Русский](RU-UO-Commands-22#entry-api-uo-lowjournal) · [English](EN-UO-Commands-17#entry-api-uo-lowjournal) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lowjournal) · [Français](FR-UO-Commands-19#entry-api-uo-lowjournal) · [Italiano](IT-UO-Commands-18#entry-api-uo-lowjournal) · [Español](ES-UO-Commands-18#entry-api-uo-lowjournal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lowjournal) · [日本語](JA-UO-Commands-20#entry-api-uo-lowjournal) · [한국어](KO-UO-Commands-19#entry-api-uo-lowjournal)

<a name="entry-api-uo-lowjournal-uolowjournal"></a>
## UO.LowJournal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lowjournal-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LowJournal();
```

Возвращает минимальный доступный индекс журнала.

<a name="entry-api-uo-lowjournal-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lowjournal-возвращает"></a>
### Возвращает
int: -1 при пустом журнале; иначе 0 — индекс самой новой доступной записи. Journal/GetJournal используют нулевые индексы от новой записи к старой; положительный результат InJournal использует другой, единичный отсчёт.

<a name="entry-api-uo-lowjournal-поведение"></a>
### Поведение

- Новые сообщения и очистка изменяют границы. Здесь действует порядок Journal(0) от новой записи к старой.

<a name="entry-api-uo-lowjournal-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lowjournal-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LowJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lowjournal-1-проверить-наличие-записей--прямой-скрипт"></a>
#### 1. Проверить наличие записей — прямой скрипт

**Параметры и ход выполнения:**

- Отрицательная граница означает пустой буфер.
- При непустом буфере Journal(0) читает новую запись.

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-2-прочитать-строку-на-границе--функция-сценария"></a>
#### 2. Прочитать строку на границе — функция сценария

**Параметры и ход выполнения:**

- index передаётся непосредственно в Journal, без вычитания единицы.
- Индекс может сдвинуться при входящих сообщениях; буфер не замораживается между вызовами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-3-прочитать-диапазон-текущего-журнала--класс-сценария"></a>
#### 3. Прочитать диапазон текущего журнала — класс сценария

**Параметры и ход выполнения:**

- LowJournal и HighJournal образуют границы индексов. Это не число строк; содержимое журнала может меняться между вызовами.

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lowjournal-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lowjournal-uolowjournal--uolowjournal"></a>
#### `UO.LowJournal()` — `UO.LowJournal()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a21f1e736cd3677b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](RU-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-luck"></a>

[Українська](UO-Commands-22#entry-api-uo-luck) · [Русский](RU-UO-Commands-22#entry-api-uo-luck) · [English](EN-UO-Commands-17#entry-api-uo-luck) · [Deutsch](DE-UO-Commands-18#entry-api-uo-luck) · [Français](FR-UO-Commands-19#entry-api-uo-luck) · [Italiano](IT-UO-Commands-18#entry-api-uo-luck) · [Español](ES-UO-Commands-18#entry-api-uo-luck) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-luck) · [日本語](JA-UO-Commands-20#entry-api-uo-luck) · [한국어](KO-UO-Commands-19#entry-api-uo-luck)

<a name="entry-api-uo-luck-uoluck"></a>
## UO.Luck

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-luck-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Luck();
```

Читает счётчик статуса своего персонажа: очки удачи.

<a name="entry-api-uo-luck-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-luck-возвращает"></a>
### Возвращает

int — очки удачи, 0..65535 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="entry-api-uo-luck-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Luck, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Luck читает серверные очки удачи, сохранённые как UInt16, из статуса type >= 4. Это не процент, случайное число или гарантия качества добычи. При чтении клиент не вычисляет шанс выпадения и не прибавляет бонусы экипировки.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="entry-api-uo-luck-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-luck-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="entry-api-uo-luck-1-вывести-сохранённый-счётчик--прямой-скрипт"></a>
#### 1. Вывести сохранённый счётчик — прямой скрипт

**Параметры и ход выполнения:**

- value хранит один вызов без аргументов для собственного персонажа; Convert.ToString форматирует число для журнала, не меняя его смысл.

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-luck-2-наблюдать-изменение--функция-сценария"></a>
#### 2. Наблюдать изменение — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(500) разделяет before и after на 500 миллисекунд. difference может быть положительной, нулевой или отрицательной; промежуточные обновления и смена персонажа могут быть пропущены. Пауза относится к примеру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-luck-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- LuckAtLeast(minimum) получает числовое требование; 1000 — пример, не предел или процент. Отвергает отсутствие Player, один раз читает удачу и возвращает bool: true либо false по value >= minimum. Сама удача не bool. Сравниваются кэшированные очки, выпадение добычи не предсказывается.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-luck-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-luck-uoluck--uoluck"></a>
#### `UO.Luck()` — `UO.Luck()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-cfa7193494159889).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](RU-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mfgi"></a>

[Українська](UO-Commands-22#entry-api-uo-mfgi) · [Русский](RU-UO-Commands-22#entry-api-uo-mfgi) · [English](EN-UO-Commands-17#entry-api-uo-mfgi) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mfgi) · [Français](FR-UO-Commands-19#entry-api-uo-mfgi) · [Italiano](IT-UO-Commands-18#entry-api-uo-mfgi) · [Español](ES-UO-Commands-18#entry-api-uo-mfgi) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-mfgi) · [日本語](JA-UO-Commands-20#entry-api-uo-mfgi) · [한국어](KO-UO-Commands-19#entry-api-uo-mfgi)

<a name="entry-api-uo-mfgi-uomfgi"></a>
## UO.MFGI

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-mfgi-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MFGI();
```

Печатает текущий список результатов поиска.

<a name="entry-api-uo-mfgi-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-mfgi-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-mfgi-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias читает GetFoundItems, форматирует каждый serial как 0xXXXXXXXX и соединяет строки разделителем " | ". Новый поиск не выполняется; пустой список даёт пустую строку.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="entry-api-uo-mfgi-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-mfgi-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="entry-api-uo-mfgi-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает текущий список результатов поиска.

```csharp
UO.MFGI();
```

<a name="entry-api-uo-mfgi-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias читает GetFoundItems, форматирует каждый serial как 0xXXXXXXXX и соединяет строки разделителем " | ". Новый поиск не выполняется; пустой список даёт пустую строку.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="entry-api-uo-mfgi-3-полная-вспомогательная-функция--класс-сценария"></a>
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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mfgi-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-5#helper-545117d72a8959d0).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](RU-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-makefakeitem"></a>

[Українська](UO-Commands-22#entry-api-uo-makefakeitem) · [Русский](RU-UO-Commands-22#entry-api-uo-makefakeitem) · [English](EN-UO-Commands-17#entry-api-uo-makefakeitem) · [Deutsch](DE-UO-Commands-18#entry-api-uo-makefakeitem) · [Français](FR-UO-Commands-19#entry-api-uo-makefakeitem) · [Italiano](IT-UO-Commands-18#entry-api-uo-makefakeitem) · [Español](ES-UO-Commands-18#entry-api-uo-makefakeitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-makefakeitem) · [日本語](JA-UO-Commands-20#entry-api-uo-makefakeitem) · [한국어](KO-UO-Commands-19#entry-api-uo-makefakeitem)

<a name="entry-api-uo-makefakeitem-uomakefakeitem"></a>
## UO.MakeFakeItem

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-makefakeitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
```

Создаёт или изменяет только локальный предмет клиента.

<a name="entry-api-uo-makefakeitem-параметры"></a>
### Параметры

- `type` — Обязательный graphic 1..65535; не именованный type через ResolveType: эта legacy-ветка использует Arg/int.
- `serial` — Необязательный serial предмета. 0 (по умолчанию) выделяет свободный ID из локального диапазона около 0x7FFEFFFF; явный item serial может совпасть с уже загруженным предметом и изменить его локальную модель.
- `count` — Необязательное количество, по умолчанию 1. Неположительное становится 1; максимум 65535.
- `color` — Необязательный hue, по умолчанию 0; ограничивается до 0..65535.
- `x` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.
- `y` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.

<a name="entry-api-uo-makefakeitem-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-makefakeitem-поведение"></a>
### Поведение

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.
- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

<a name="entry-api-uo-makefakeitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-makefakeitem-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Создаёт или изменяет только локальный предмет клиента.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="entry-api-uo-makefakeitem-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-makefakeitem-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**Параметры:** `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**Параметры:** `type` (Any), `serial` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mana"></a>

[Українська](UO-Commands-22#entry-api-uo-mana) · [Русский](RU-UO-Commands-22#entry-api-uo-mana) · [English](EN-UO-Commands-17#entry-api-uo-mana) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mana) · [Français](FR-UO-Commands-19#entry-api-uo-mana) · [Italiano](IT-UO-Commands-18#entry-api-uo-mana) · [Español](ES-UO-Commands-18#entry-api-uo-mana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mana) · [日本語](JA-UO-Commands-20#entry-api-uo-mana) · [한국어](KO-UO-Commands-19#entry-api-uo-mana)

<a name="entry-api-uo-mana-uomana"></a>
## UO.Mana

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-mana-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.Mana();
```

Читает текущую ману из локальной модели.

<a name="entry-api-uo-mana-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-mana-возвращает"></a>
### Возвращает

int — значение поля Mana, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="entry-api-uo-mana-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="entry-api-uo-mana-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-mana-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-mana-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="entry-api-uo-mana-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mana-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- У этого имени нет формы с ID. ReadValue без параметров читает self; два вызова разделены UO.Wait(1000). Сравнение двух снимков может пропустить промежуточные изменения.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mana-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-mana-uomana--uomana"></a>
#### `UO.Mana()` — `UO.Mana()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-d046fb270cdbc90f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](RU-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-massmove"></a>

[Українська](UO-Commands-22#entry-api-uo-massmove) · [Русский](RU-UO-Commands-22#entry-api-uo-massmove) · [English](EN-UO-Commands-17#entry-api-uo-massmove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-massmove) · [Français](FR-UO-Commands-19#entry-api-uo-massmove) · [Italiano](IT-UO-Commands-18#entry-api-uo-massmove) · [Español](ES-UO-Commands-18#entry-api-uo-massmove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-massmove) · [日本語](JA-UO-Commands-20#entry-api-uo-massmove) · [한국어](KO-UO-Commands-19#entry-api-uo-massmove)

<a name="entry-api-uo-massmove-uomassmove"></a>
## UO.MassMove

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-massmove-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

Включает одноразовый массовый перенос предметов выбранного типа. После Activate MassMove перетащите один подходящий предмет мышью: из него определяется исходный контейнер. Остальные предметы этого типа из того же источника следуют автоматически. Третий параметр — TYPE/Graphic, не ID предмета. Все формы включают ожидание первого ручного переноса; явное назначение задаёт, куда он пойдёт.

<a name="entry-api-uo-massmove-параметры"></a>
### Параметры

- `delay` — Первый параметр — задержка между запросами переноса в миллисекундах, целое число от 0 до 2147483647. 350 означает 0,35 секунды. При 0 отправляется не более одного очередного переноса за игровой кадр. Задержка не добавляется к GrabDelay. Отрицательное значение выключает режим и очищает очередь; для выключения предпочтительна ясная запись UO.MassMove().
- `quantity` — Второй параметр — ОБЩИЙ предел отдельных предметов-объектов (items), включая первый ручной перенос. Один стек/стопка считается одним item независимо от количества внутри. 50 означает до 50 целых стопок либо 50 одиночных предметов. Стек по этому лимиту НЕ разделяется. 0 или отсутствие параметра — все подходящие items. Отрицательные значения недопустимы.
- `type` — Третий параметр — код типа предмета (Graphic/Type), целое 0..65535, например 0x0EED или строка "0x0EED" для золота. Это НЕ serial/ID и НЕ имя AddObject. 0 или отсутствие определяет тип по первому ручному переносу. При явном типе перетаскивание другого типа не активирует очередь; режим продолжает ждать подходящий предмет.
- `destination` — Четвёртый параметр — назначение. Serial сундука (число/hex-строка) или сохранённое имя AddObject выбирает контейнер; X/Y — место внутри его окна. backpack, self и my выбирают рюкзак текущего персонажа, также с координатами внутри рюкзака. ground или 0 выбирает землю: X/Y/Z — абсолютная позиция на карте, все три параметра обязательны. lastcontainer — последний открытый контейнер; lastobject, lasttarget, lastcorpse, finditem, laststatus допустимы, если указывают на доступный контейнер. receiving и catchbag выбирают установленный SetCatchBag контейнер, а если он не установлен — рюкзак. self/my здесь означают именно рюкзак, хотя GetX(self) читает позицию персонажа. Имена сравниваются без учёта регистра; неизвестное или ещё не установленное имя даёт ошибку, а не сбрасывает предмет на землю. Без destination место запоминается из первого ручного сброса: можно положить образец как внутрь контейнера, так и на землю. Для земли запоминаются мировые X/Y/Z первого сброса.
- `x` — Пятый параметр. Для контейнера — координата внутри контейнера; -1 или 65535 означает автоматическое размещение. Для земли — абсолютная координата карты, от 0 до 65535. При форме без X/Y/Z в явном контейнере используется -1.
- `y` — Шестой параметр. Для контейнера — координата внутри контейнера, -1/65535 для автоматического размещения; для земли — абсолютная координата карты 0..65535. При форме без координат в явном контейнере используется -1.
- `z` — Седьмой параметр — высота назначения, целое -128..127. В контейнере обычно 0; на земле укажите реальную высоту. В короткой форме высота и X/Y берутся из ручного переноса.

<a name="entry-api-uo-massmove-возвращает"></a>
### Возвращает

void: значения нет. Activate MassMove означает включение ожидания ручного переноса. Итоговая строка сообщает число отдельных items, для которых отправлены запросы, включая первый. Стек считается одним item; результат не подтверждает принятие каждого запроса сервером.

<a name="entry-api-uo-massmove-поведение"></a>
### Поведение

- Зарегистрированы формы с 0, 1, 2, 3, 4 и 7 аргументами. X/Y/Z задаются только вместе. Формы с 5, 6 или 8 аргументами не поддерживаются. Порядок: delay, quantity, type, destination, x, y, z.
- Активируйте режим ДО захвата мышью. Первый ручной перенос считается одним item: стек из 1000 переносится целиком и расходует только одно место из лимита 50. Включённый режим берёт полные стеки без диалога разделения. Если часть стека была взята до включения, такой перенос отклоняется: положите часть обратно и начните заново.
- Одна активация относится к одному ручному переносу. После выбора образца режим выбора выключается; оставшаяся очередь обрабатывается автоматически. Обычный вызов MoveItem из другого скрипта не считается ручным выбором образца.
- Сравнивается тип Graphic. Цвет в этой команде не фильтруется. Обрабатывается только прямое содержимое исходного контейнера; вложенные сумки не раскрываются. Новые предметы, появившиеся после создания очереди, в неё не добавляются. Если образец лежал на земле, учитываются загруженные предметы того же типа в радиусе захвата.
- Количество — верхний предел запросов. Команда не повторяет отвергнутые сервером переносы автоматически. При отказе сервера, недоступном назначении, смерти персонажа или невозможности взять очередной предмет операция прекращается. При занятом курсоре очередь ждёт освобождения до 5 секунд.
- UO.MassMove() выключает режим и отменяет оставшуюся очередь. UO.TerminateAll() и выход с персонажа также отменяют её. Уже отправленный запрос отменой не откатывается. Очередь исполняется клиентом после возврата команды; следующая строка скрипта не означает, что сервер уже завершил перенос.
- Для полного переноса содержимого разных типов используйте EmptyContainer. Для переноса одного конкретного предмета — MoveItem. Восемь аргументов source, type, color, destination, x, y, z, delay относятся к MoveItems, а не к MassMove.
- Повторный корректный вызов этой же команды, пока режим ещё ждёт первого переноса мышью, выключает ожидание: Deactivate MassMove/MassPriceMove появляется прямо в игровом окне. Следующий вызов снова включает режим. После первого переноса для остановки оставшейся очереди используйте форму без аргументов. Уже отправленные запросы не откатываются.

<a name="entry-api-uo-massmove-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-massmove-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="entry-api-uo-massmove-1-включить-перенос-мышью-без-ограничения-количества--прямой-скрипт"></a>
#### 1. Включить перенос мышью без ограничения количества — прямой скрипт

**Параметры и ход выполнения:**

- delay=350: следующие запросы разделены минимум 350 мс. quantity=0: верхнего пользовательского лимита нет.
- type, destination и X/Y/Z не переданы. После Activate MassMove перетащите образец из сумки в сундук: тип и источник берутся из него, назначение — из места сброса.
- Если образец — золото, перемещаются загруженные стеки золота того же исходного контейнера. Предметы других типов остаются. Print только поясняет последующее ручное действие.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="entry-api-uo-massmove-2-перенести-50-целых-стопок-из-100--функция-сценария"></a>
#### 2. Перенести 50 целых стопок из 100 — функция сценария

**Параметры и ход выполнения:**

- delay задаёт 350 мс. total передаётся во второй параметр quantity и ограничивает ВСЮ операцию 50 отдельными items.
- Если в источнике лежат 100 стопок одного типа, будут перенесены 50 стопок целиком: первая ручная и ещё 49. В каждой стопке может быть разное количество; оно не влияет на счётчик. Если это одиночные предметы, переносятся 50 одиночных предметов.
- Остальные параметры отсутствуют: первый захват и назначение выбираются мышью после вызова.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="entry-api-uo-massmove-3-выбрать-тип-золота-и-задать-сундук-заранее--класс-сценария"></a>
#### 3. Выбрать тип золота и задать сундук заранее — класс сценария

**Параметры и ход выполнения:**

- goldType — TYPE золота, не ID отдельной стопки. AddObject сохраняет serial сундука в chest; замените 0x40005678 своим ID.
- delay=350 мс, quantity=50 отдельных items, type=0x0EED, destination=chest. В лимит входят первая стопка и ещё не более 49; все целиком.
- x=-1 и y=-1 задают автоматическое размещение в сундуке, z=0. Это все семь параметров.
- Очередь начнётся после ручного перетаскивания золота. Его исходная сумка станет источником. Явный chest заменяет место сброса мыши; предмет другого типа очередь не запускает.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-4-выбрать-образец-мышью-но-заранее-задать-землю--прямой-скрипт"></a>
#### 4. Выбрать образец мышью, но заранее задать землю — прямой скрипт

**Параметры и ход выполнения:**

- delay=350 мс, quantity=0 — все подходящие items. type=0 берёт тип из будущего ручного переноса.
- destination=0 означает землю, поэтому указана полная тройка x,y,z. GetX/GetY/GetZ здесь возвращают текущую позицию персонажа.
- После вызова возьмите и сбросьте мышью образец. Команда отправит его и остальные подходящие items на указанные координаты, даже если мышь была над контейнером. Сервер проверяет доступность земли.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="entry-api-uo-massmove-5-перенести-до-десяти-предметов-известного-типа-в-рюкзак--функция-сценария"></a>
#### 5. Перенести до десяти предметов известного типа в рюкзак — функция сценария

**Параметры и ход выполнения:**

- delay=500 — полсекунды; quantity=10 — десять отдельных предметов/стеков за всю операцию.
- type=0x0F7A — графический тип предмета. Укажите свой тип; серийный номер вида 0x40001234 здесь недопустим.
- destination=backpack — рюкзак персонажа. Координаты не переданы, поэтому внутри него используются x=-1, y=-1, z=0.
- Первым ручным переносом подходящего предмета выбирается источник. Если источник — уже рюкзак, выберите другую исходную сумку для полезного переноса.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="entry-api-uo-massmove-6-выбрать-место-внутри-сундука-по-уже-лежащему-предмету--класс-сценария"></a>
#### 6. Выбрать место внутри сундука по уже лежащему предмету — класс сценария

**Параметры и ход выполнения:**

- Сначала вручную положите предмет в нужное место сундука. Первый AddObject выбирает сам сундук и сохраняет его ID в chest. Второй выбирает предмет внутри него и сохраняет ID в position_sample.
- GetX/GetY для предмета внутри контейнера возвращают его координаты внутри этого контейнера. Они не зависят от того, где на экране расположено окно сундука.
- delay=350 мс, quantity=50 целых items, type=0 определяется будущим ручным переносом из источника, destination=chest.
- x и y задают выбранное место внутри сундука, последний z=0. Предмет position_sample служит только для чтения координат; источник и переносимый тип определяются последующим ручным переносом.
- Для рюкзака замените chest на backpack или self. Для земли используйте ground и координаты карты, например UO.GetX(), UO.GetY(), UO.GetZ() без аргументов для текущей позиции персонажа.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-7-из-сундука-на-землю-выбрать-место-мышью--прямой-скрипт"></a>
#### 7. Из сундука на землю: выбрать место мышью — прямой скрипт

**Параметры и ход выполнения:**

- delay=350 — не менее 350 мс между последующими запросами. quantity=50 — до 50 отдельных items/целых стопок, включая образец; это не 50 единиц из одного стека.
- После Activate MassMove возьмите предмет в открытом сундуке и положите мышью на землю. Его тип и исходный сундук определяются по образцу; мировые X/Y/Z назначения запоминаются по месту этого сброса.
- Остальные загруженные предметы того же типа из этого сундука направляются на ту же точку земли. Содержимое вложенных сумок и другие типы не затрагиваются. Для всех подходящих items вместо 50 укажите 0.
- У MassMove нет возвращаемого значения. Процедура завершается после включения режима, очередь продолжает работать в клиенте. Итоговое сообщение считает отправленные запросы, а не подтверждения сервера. Для отмены оставшейся очереди вызовите UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-massmove-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**Параметры:** `delay` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


