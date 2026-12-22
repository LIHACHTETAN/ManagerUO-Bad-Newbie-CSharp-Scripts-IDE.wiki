# Команды UO 5

<a name="entry-api-uo-clientrequestobjecttarget"></a>

[Українська](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget)

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientrequestobjecttarget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientRequestObjectTarget();
```

Открывает локальный прицел для ручного выбора предмета или персонажа.

<a name="entry-api-uo-clientrequestobjecttarget-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clientrequestobjecttarget-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-clientrequestobjecttarget-поведение"></a>
### Поведение

- Предыдущий результат этого runtime сбрасывается. Команда возвращает сразу, не дожидаясь клика.
- Результат читается через ClientTargetResponse после WaitForClientTargetResponse либо ClientTargetResponsePresent.
- Остановка выполняющейся процедуры снимает принадлежащий ей прицел в ближайшем кадре. Если другой запрос уже заменил курсор, его отмена не затрагивает.
- Один прицел клиентского интерфейса нельзя одновременно использовать для двух независимых ручных выборов. Не запускайте новый запрос, пока не обработали предыдущий.

<a name="entry-api-uo-clientrequestobjecttarget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientrequestobjecttarget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="entry-api-uo-clientrequestobjecttarget-1-выбрать-предмет-или-персонажа--прямой-скрипт"></a>
#### 1. Выбрать предмет или персонажа — прямой скрипт

**Параметры и ход выполнения:**

- 5000 — тайм-аут ожидания клика в миллисекундах. Новый запрос сбрасывает предыдущий результат.
- Массив из пяти полей означает выбранный объект. result[0] — serial, а не type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-2-отмена-является-ответом-но-не-объектом--функция-сценария"></a>
#### 2. Отмена является ответом, но не объектом — функция сценария

**Параметры и ход выполнения:**

- CancelTarget отменяет локальный выбор; callback возвращает пустой результат.
- ClientTargetResponsePresent даёт 1, но длина массива равна 0. Не обращайтесь к result[0] без проверки длины.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-3-выбрать-объект-и-сохранить-именованную-ссылку--класс-сценария"></a>
#### 3. Выбрать объект и сохранить именованную ссылку — класс сценария

**Параметры и ход выполнения:**

- Ответ содержит пять полей; serial находится в result[0]. Тайм-аут и отмена не дают пригодного serial.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequestobjecttarget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](RU-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientrequesttiletarget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientRequestTileTarget();
```

Открывает локальный прицел для ручного выбора точки/тайла или объекта.

<a name="entry-api-uo-clientrequesttiletarget-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clientrequesttiletarget-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-clientrequesttiletarget-поведение"></a>
### Поведение

- Предыдущий результат этого runtime сбрасывается. Команда возвращает сразу, не дожидаясь клика.
- Результат читается через ClientTargetResponse после WaitForClientTargetResponse либо ClientTargetResponsePresent.
- Остановка выполняющейся процедуры снимает принадлежащий ей прицел в ближайшем кадре. Если другой запрос уже заменил курсор, его отмена не затрагивает.
- Один прицел клиентского интерфейса нельзя одновременно использовать для двух независимых ручных выборов. Не запускайте новый запрос, пока не обработали предыдущий.

<a name="entry-api-uo-clientrequesttiletarget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientrequesttiletarget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1-прочитать-координаты-выбранного-тайла--прямой-скрипт"></a>
#### 1. Прочитать координаты выбранного тайла — прямой скрипт

**Параметры и ход выполнения:**

- result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла мира serial result[0] равен 0.
- Тип, координаты и serial — отдельные поля. Индекса статического слоя в этом массиве нет.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2-сохранить-координаты-выбранной-клетки--функция-сценария"></a>
#### 2. Сохранить координаты выбранной клетки — функция сценария

**Параметры и ход выполнения:**

- Для клетки X/Y/Z находятся в полях 2/3/4. Global хранит строки; graphic и serial здесь не подменяют координаты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3-прервать-локальный-выбор-клетки--класс-сценария"></a>
#### 3. Прервать локальный выбор клетки — класс сценария

**Параметры и ход выполнения:**

- CancelTarget отменяет локальный курсор. Наличие callback после отмены не означает наличие успешного выбора.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](RU-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clienttargetresponse-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientTargetResponse();
```

Копирует результат последнего локального ClientRequest* в массив.

<a name="entry-api-uo-clienttargetresponse-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clienttargetresponse-возвращает"></a>
### Возвращает

Array из пяти int: [0]=serial объекта (0 у земли/статики), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Пустой массив возвращается до выбора, после сброса новым запросом, при отмене или неподходящем выборе. Отсутствуют hue, map, индекс статического слоя и признак land/static. Это не объект с именованными полями.

<a name="entry-api-uo-clienttargetresponse-поведение"></a>
### Поведение

- Чтение не потребляет результат: его можно прочитать повторно. Новый ClientRequest* заменяет его.
- Всегда проверяйте ArrayLength(result)=5 перед обращением по индексам.

<a name="entry-api-uo-clienttargetresponse-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clienttargetresponse-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1-выбрать-предмет-или-персонажа--прямой-скрипт"></a>
#### 1. Выбрать предмет или персонажа — прямой скрипт

**Параметры и ход выполнения:**

- 5000 — тайм-аут ожидания клика в миллисекундах. Новый запрос сбрасывает предыдущий результат.
- Массив из пяти полей означает выбранный объект. result[0] — serial, а не type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-2-прочитать-координаты-выбранного-тайла--функция-сценария"></a>
#### 2. Прочитать координаты выбранного тайла — функция сценария

**Параметры и ход выполнения:**

- result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла мира serial result[0] равен 0.
- Тип, координаты и serial — отдельные поля. Индекса статического слоя в этом массиве нет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-3-отмена-является-ответом-но-не-объектом--класс-сценария"></a>
#### 3. Отмена является ответом, но не объектом — класс сценария

**Параметры и ход выполнения:**

- CancelTarget отменяет локальный выбор; callback возвращает пустой результат.
- ClientTargetResponsePresent даёт 1, но длина массива равна 0. Не обращайтесь к result[0] без проверки длины.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](RU-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponsepresent"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent)

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clienttargetresponsepresent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Проверяет, получен ли ответ на последний локальный запрос выбора.

<a name="entry-api-uo-clienttargetresponsepresent-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clienttargetresponsepresent-возвращает"></a>
### Возвращает

int 1 — callback уже ответил, включая отмену; 0 — новый выбор ещё не завершён. Значение 1 не гарантирует наличие объекта: при отмене ClientTargetResponse возвращает пустой Array.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-clienttargetresponsepresent-поведение"></a>
### Поведение

- Не означает наличие серверного прицела и не описывает очередь WaitTarget.
- Чтение результата не сбрасывает этот флаг; его сбрасывает следующий ClientRequest*.

<a name="entry-api-uo-clienttargetresponsepresent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clienttargetresponsepresent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponsepresent-1-отмена-является-ответом-но-не-объектом--прямой-скрипт"></a>
#### 1. Отмена является ответом, но не объектом — прямой скрипт

**Параметры и ход выполнения:**

- CancelTarget отменяет локальный выбор; callback возвращает пустой результат.
- ClientTargetResponsePresent даёт 1, но длина массива равна 0. Не обращайтесь к result[0] без проверки длины.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponsepresent-2-проверить-готовность-после-выбора-объекта--функция-сценария"></a>
#### 2. Проверить готовность после выбора объекта — функция сценария

**Параметры и ход выполнения:**

- Проверяются и готовность ответа, и его содержимое. Признак 1 не является serial объекта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="entry-api-uo-clienttargetresponsepresent-3-опрос-готовности-выбора-клетки--класс-сценария"></a>
#### 3. Опрос готовности выбора клетки — класс сценария

**Параметры и ход выполнения:**

- Поллинг ограничен пятью секундами. При отсутствии ответа курсор отменяется; поля X/Y/Z читаются только из полного ответа.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponsepresent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](RU-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientgump"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientgump) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientgump) · [English](EN-UO-Commands-04#entry-api-uo-closeclientgump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientgump) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientgump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientgump) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientgump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientgump) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientgump)

<a name="entry-api-uo-closeclientgump-uocloseclientgump"></a>
## UO.CloseClientGump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closeclientgump-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseClientGump(object? id);
```

Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.

<a name="entry-api-uo-closeclientgump-параметры"></a>
### Параметры

- `id` — int/числовой ID gump, сравниваемый с ServerSerial. Это не индекс списка и не local serial.

<a name="entry-api-uo-closeclientgump-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-closeclientgump-поведение"></a>
### Поведение

- Перебирает ServerGumpsUnsafe, создаёт снимок всех совпадений и вызывает Dispose. Не отправляет кнопку 0 или результат формы серверу. Если совпадений нет, ничего не меняет.

<a name="entry-api-uo-closeclientgump-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closeclientgump-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="entry-api-uo-closeclientgump-1-закрыть-первый-gump-по-id--прямой-скрипт"></a>
#### 1. Закрыть первый gump по ID — прямой скрипт

**Параметры и ход выполнения:**

- GetGumpID предоставляет server ID; CloseClientGump удаляет совпавшие локальные окна.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientgump-2-id-из-переменной--функция-сценария"></a>
#### 2. ID из переменной — функция сценария

**Параметры и ход выполнения:**

- Укажите ID нужного серверного gump; отсутствие совпадений допустимо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="entry-api-uo-closeclientgump-3-повторное-закрытие--класс-сценария"></a>
#### 3. Повторное закрытие — класс сценария

**Параметры и ход выполнения:**

- После первого Dispose второе закрытие обычно уже не находит окно.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientgump-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**Параметры:** `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](RU-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientuiwindow"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientuiwindow) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) · [English](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow)

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindow"></a>
## UO.CloseClientUIWindow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closeclientuiwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Закрывает локальное окно клиента заданного вида для конкретного объекта. Например, можно убрать бумажную куклу персонажа, его статус или окно рюкзака. Команда не закрывает игровой клиент и не отвечает на кнопки серверного gump.

<a name="entry-api-uo-closeclientuiwindow-параметры"></a>
### Параметры

- `uiWindowType` — Обязательный числовой код окна: 0 — paperdoll (экипировка), 1 — статус персонажа, 2 — профиль, 3 — контейнер. Это отдельный список из четырёх кодов, не graphic/type тела и не ID серверного gump. Другие числа не находят окно.
- `id` — Serial объекта, которому принадлежит окно: self/serial персонажа для типов 0..2, backpack/serial контейнера для типа 3. Принимаются число, hex-строка или разрешаемый объектный алиас. Это не номер окна в списке InfoGumps. Неизвестный объектный алиас преобразуется в 0.

<a name="entry-api-uo-closeclientuiwindow-возвращает"></a>
### Возвращает

void — значения нет. Вызов пишется отдельной строкой, без var result = и без if UO.CloseClientUIWindow(...). Если подходящего открытого окна нет, ничего не происходит; команда не возвращает true/false.

<a name="entry-api-uo-closeclientuiwindow-поведение"></a>
### Поведение

- Оба параметра обязательны. Сравниваются и класс окна, и LocalSerial. Вызов с (3, self) не означает рюкзак: для рюкзака нужен backpack.
- Обход затрагивает открытые, ещё не уничтоженные окна данного типа/serial; все совпавшие окна закрываются на игровом потоке. Остальные окна остаются открытыми.
- Закрывается интерфейс, предметы из контейнера не удаляются, персонаж не исчезает из мира. Повторять безопасно: если окно уже закрыто, совпадения нет.
- Для серверных диалогов изучите [UO.CloseSimpleGump](RU-UO-Commands-05#entry-api-uo-closesimplegump) и [UO.NumGumpButton](RU-UO-Commands-24#entry-api-uo-numgumpbutton); коды 0..3 этой команды там не применяются.

<a name="entry-api-uo-closeclientuiwindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closeclientuiwindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-1-убрать-свою-бумажную-куклу--прямой-скрипт"></a>
#### 1. Убрать свою бумажную куклу — прямой скрипт

**Параметры и ход выполнения:**

- Закрывается только окно экипировки своего персонажа; его статус, профиль и рюкзак остаются отдельными окнами.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-2-закрыть-окно-рюкзака-после-работы-с-вещами--функция-сценария"></a>
#### 2. Закрыть окно рюкзака после работы с вещами — функция сценария

**Параметры и ход выполнения:**

- Если рюкзак не был открыт, действие ничего не изменит. Эта команда не перемещает предметы и не возвращает результат.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientuiwindow-3-убрать-статус-и-профиль-выбранного-персонажа--класс-сценария"></a>
#### 3. Убрать статус и профиль выбранного персонажа — класс сценария

**Параметры и ход выполнения:**

- 1 — статус, 2 — профиль. id — serial выбранного mobile. ASC(text,0) здесь разбирает строковый serial в число с запасным 0. Пользовательская процедура ничего не обещает про наличие окна; оба вызова имеют Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientuiwindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Параметры:** `uiWindowType` (Any), `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](RU-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closehandle"></a>

[Українська](UO-Commands-05#entry-api-uo-closehandle) · [Русский](RU-UO-Commands-05#entry-api-uo-closehandle) · [English](EN-UO-Commands-04#entry-api-uo-closehandle) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closehandle) · [Français](FR-UO-Commands-04#entry-api-uo-closehandle) · [Italiano](IT-UO-Commands-04#entry-api-uo-closehandle) · [Español](ES-UO-Commands-04#entry-api-uo-closehandle) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) · [日本語](JA-UO-Commands-04#entry-api-uo-closehandle) · [한국어](KO-UO-Commands-04#entry-api-uo-closehandle)

<a name="entry-api-uo-closehandle-uoclosehandle"></a>
## UO.CloseHandle

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closehandle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseHandle();
```

Запрашивает выход текущего приложения клиента через Client.Game.Exit.

<a name="entry-api-uo-closehandle-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-closehandle-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-closehandle-поведение"></a>
### Поведение

- CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

<a name="entry-api-uo-closehandle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closehandle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-1-завершить-клиент--прямой-скрипт"></a>
#### 1. Завершить клиент — прямой скрипт

**Параметры и ход выполнения:**

- Вызов запрашивает завершение приложения клиента.

```csharp
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-2-явное-условие-завершения--функция-сценария"></a>
#### 2. Явное условие завершения — функция сценария

**Параметры и ход выполнения:**

- Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closehandle-3-процедура-завершения--класс-сценария"></a>
#### 3. Процедура завершения — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper допускает явное включение выхода.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closehandle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](RU-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](RU-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closemenu"></a>

[Українська](UO-Commands-05#entry-api-uo-closemenu) · [Русский](RU-UO-Commands-05#entry-api-uo-closemenu) · [English](EN-UO-Commands-04#entry-api-uo-closemenu) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closemenu) · [Français](FR-UO-Commands-04#entry-api-uo-closemenu) · [Italiano](IT-UO-Commands-04#entry-api-uo-closemenu) · [Español](ES-UO-Commands-04#entry-api-uo-closemenu) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) · [日本語](JA-UO-Commands-04#entry-api-uo-closemenu) · [한국어](KO-UO-Commands-04#entry-api-uo-closemenu)

<a name="entry-api-uo-closemenu-uoclosemenu"></a>
## UO.CloseMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closemenu-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseMenu();
```

Отменяет все активные старые серверные меню через CancelForBadNewbie.

<a name="entry-api-uo-closemenu-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-closemenu-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-closemenu-поведение"></a>
### Поведение

- Перебирает снимок ServerMenus и отменяет каждую модель. Не удаляет автоматические menu hooks и не закрывает произвольные gump/interface окна.

<a name="entry-api-uo-closemenu-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closemenu-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-1-отменить-открытые-меню--прямой-скрипт"></a>
#### 1. Отменить открытые меню — прямой скрипт

**Параметры и ход выполнения:**

- Отмена относится к старым MenuGump/серверным меню.

```csharp
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-2-удалить-hooks-и-отменить-меню--функция-сценария"></a>
#### 2. Удалить hooks и отменить меню — функция сценария

**Параметры и ход выполнения:**

- Набор автоматического выбора и открытые меню обрабатываются отдельными командами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="entry-api-uo-closemenu-3-отменить-после-просмотра--класс-сценария"></a>
#### 3. Отменить после просмотра — класс сценария

**Параметры и ход выполнения:**

- Снимок списка сохраняется в items даже после отмены меню.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closemenu-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-2101e20177ad39a6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](RU-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closesimplegump"></a>

[Українська](UO-Commands-05#entry-api-uo-closesimplegump) · [Русский](RU-UO-Commands-05#entry-api-uo-closesimplegump) · [English](EN-UO-Commands-04#entry-api-uo-closesimplegump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closesimplegump) · [Français](FR-UO-Commands-04#entry-api-uo-closesimplegump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closesimplegump) · [Español](ES-UO-Commands-04#entry-api-uo-closesimplegump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) · [日本語](JA-UO-Commands-04#entry-api-uo-closesimplegump) · [한국어](KO-UO-Commands-04#entry-api-uo-closesimplegump)

<a name="entry-api-uo-closesimplegump-uoclosesimplegump"></a>
## UO.CloseSimpleGump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closesimplegump-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.

<a name="entry-api-uo-closesimplegump-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-closesimplegump-возвращает"></a>
### Возвращает

void — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или bool.

<a name="entry-api-uo-closesimplegump-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Недействительный индекс и NoClose ничего не меняют. Команда не отправляет ответ кнопки серверу. Для такого ответа используйте SendGumpSelect.
- Закрытие изменяет список и индексы. Для массового закрытия обходите список от последнего индекса к первому.

<a name="entry-api-uo-closesimplegump-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closesimplegump-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-1-закрыть-первое-окно--прямой-скрипт"></a>
#### 1. Закрыть первое окно — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс, а не ID. Если окно запрещает закрытие, оно остаётся открытым.

```csharp
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-2-закрыть-все-разрешённые-окна--функция-сценария"></a>
#### 2. Закрыть все разрешённые окна — функция сценария

**Параметры и ход выполнения:**

- Обратный обход уменьшает влияние сдвига индексов после закрытия. При параллельном открытии новых окон повторно проверьте список.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closesimplegump-3-сохранить-информацию-перед-закрытием--класс-сценария"></a>
#### 3. Сохранить информацию перед закрытием — класс сценария

**Параметры и ход выполнения:**

- info[1] — сохранённый GumpID. Действие ничего не возвращает, поэтому результат не присваивается переменной.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closesimplegump-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](RU-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeuo"></a>

[Українська](UO-Commands-05#entry-api-uo-closeuo) · [Русский](RU-UO-Commands-05#entry-api-uo-closeuo) · [English](EN-UO-Commands-04#entry-api-uo-closeuo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeuo) · [Français](FR-UO-Commands-04#entry-api-uo-closeuo) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeuo) · [Español](ES-UO-Commands-04#entry-api-uo-closeuo) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) · [日本語](JA-UO-Commands-04#entry-api-uo-closeuo) · [한국어](KO-UO-Commands-04#entry-api-uo-closeuo)

<a name="entry-api-uo-closeuo-uocloseuo"></a>
## UO.CloseUO

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-closeuo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseUO();
```

Запрашивает выход текущего приложения клиента через Client.Game.Exit.

<a name="entry-api-uo-closeuo-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-closeuo-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-closeuo-поведение"></a>
### Поведение

- CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

<a name="entry-api-uo-closeuo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-closeuo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-1-завершить-клиент--прямой-скрипт"></a>
#### 1. Завершить клиент — прямой скрипт

**Параметры и ход выполнения:**

- Вызов запрашивает завершение приложения клиента.

```csharp
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-2-явное-условие-завершения--функция-сценария"></a>
#### 2. Явное условие завершения — функция сценария

**Параметры и ход выполнения:**

- Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeuo-3-процедура-завершения--класс-сценария"></a>
#### 3. Процедура завершения — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper допускает явное включение выхода.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeuo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](RU-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-coldresist"></a>

[Українська](UO-Commands-05#entry-api-uo-coldresist) · [Русский](RU-UO-Commands-05#entry-api-uo-coldresist) · [English](EN-UO-Commands-04#entry-api-uo-coldresist) · [Deutsch](DE-UO-Commands-04#entry-api-uo-coldresist) · [Français](FR-UO-Commands-04#entry-api-uo-coldresist) · [Italiano](IT-UO-Commands-04#entry-api-uo-coldresist) · [Español](ES-UO-Commands-04#entry-api-uo-coldresist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) · [日本語](JA-UO-Commands-04#entry-api-uo-coldresist) · [한국어](KO-UO-Commands-04#entry-api-uo-coldresist)

<a name="entry-api-uo-coldresist-uocoldresist"></a>
## UO.ColdResist

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-coldresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.ColdResist();
```

Читает поле сопротивления текущего персонажа: холод.

<a name="entry-api-uo-coldresist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-coldresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="entry-api-uo-coldresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.ColdResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-coldresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-coldresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-coldresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-coldresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-coldresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-coldresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](RU-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-colorprint"></a>

[Українська](UO-Commands-05#entry-api-uo-colorprint) · [Русский](RU-UO-Commands-05#entry-api-uo-colorprint) · [English](EN-UO-Commands-04#entry-api-uo-colorprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-colorprint) · [Français](FR-UO-Commands-04#entry-api-uo-colorprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-colorprint) · [Español](ES-UO-Commands-04#entry-api-uo-colorprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) · [日本語](JA-UO-Commands-04#entry-api-uo-colorprint) · [한국어](KO-UO-Commands-04#entry-api-uo-colorprint)

<a name="entry-api-uo-colorprint-uocolorprint"></a>
## UO.ColorPrint

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-colorprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="entry-api-uo-colorprint-параметры"></a>
### Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue. Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.

<a name="entry-api-uo-colorprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="entry-api-uo-colorprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](RU-UO-Commands-26#entry-api-uo-say) · [UO.ConColor](RU-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-colorprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-colorprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="entry-api-uo-colorprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-colorprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-colorprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-colorprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Параметры:** `color` (Any), `msg` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](RU-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-commandprefix"></a>

<a name="entry-api-uo-commandprefix-uo-commandprefix"></a>
<a name="entry-api-uo-commandprefix-uocommandprefix"></a>
## UO.CommandPrefix

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-commandprefix)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="entry-api-uo-commandprefix-uo-commandprefix-signatures"></a>
<a name="entry-api-uo-commandprefix-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-purpose"></a>
<a name="entry-api-uo-commandprefix-назначение"></a>
### Назначение

Без параметров читает; один параметр изменяет — префикс команд чата.

<a name="entry-api-uo-commandprefix-uo-commandprefix-parameters"></a>
<a name="entry-api-uo-commandprefix-параметры"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `string` | 1–8 символов, не только пробелы, без CR/LF/TAB. Новый префикс действует для следующего ввода в чат. |

Параметров нет. → getter.

<a name="entry-api-uo-commandprefix-uo-commandprefix-returns"></a>
<a name="entry-api-uo-commandprefix-возвращаемое-значение"></a>
### Возвращаемое значение

`string` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `","`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-ownership"></a>
<a name="entry-api-uo-commandprefix-область-действия"></a>
### Область действия

Это общая настройка host текущего персонажа/сессии. Она является явным исключением из локальных настроек выполнения; setter скрипта и команда чата изменяют одну проверенную конфигурацию host.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="entry-api-uo-commandprefix-uo-commandprefix-behavior"></a>
<a name="entry-api-uo-commandprefix-реальное-поведение"></a>
### Реальное поведение

Префикс выбирает существующий разбор команд чата. Его смена не отправляет речь на игровой сервер и не превращает обычный текст в код C#.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-examples"></a>
<a name="entry-api-uo-commandprefix-самостоятельные-примеры"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-chat"></a>
<a name="entry-api-uo-commandprefix-через-чат"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-related"></a>
<a name="entry-api-uo-commandprefix-связанные-команды"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)


<a name="entry-api-uo-concolor"></a>

[Українська](UO-Commands-05#entry-api-uo-concolor) · [Русский](RU-UO-Commands-05#entry-api-uo-concolor) · [English](EN-UO-Commands-04#entry-api-uo-concolor) · [Deutsch](DE-UO-Commands-04#entry-api-uo-concolor) · [Français](FR-UO-Commands-04#entry-api-uo-concolor) · [Italiano](IT-UO-Commands-04#entry-api-uo-concolor) · [Español](ES-UO-Commands-04#entry-api-uo-concolor) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-concolor) · [日本語](JA-UO-Commands-05#entry-api-uo-concolor) · [한국어](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-uoconcolor"></a>
## UO.ConColor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-concolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConColor(object? color);
```

Задаёт UO hue для последующих системных сообщений данного скриптового runtime.

<a name="entry-api-uo-concolor-параметры"></a>
### Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue.

<a name="entry-api-uo-concolor-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="entry-api-uo-concolor-поведение"></a>
### Поведение

- Влияет на последующие UO.ClientPrint, UO.AddToJournal и UO.AddToSystemJournal. Не перекрашивает прежние строки, не меняет SpeechHue профиля и не меняет цвет UO.Print без аргумента цвета. Getter прежнего цвета здесь отсутствует: храните выбранный обычный hue в своей переменной.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](RU-UO-Commands-26#entry-api-uo-say) · [UO.ConColor](RU-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-concolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="entry-api-uo-concolor-1-uoconcolor--1--прямой-скрипт"></a>
#### 1. UO.ConColor — 1 — прямой скрипт

**Параметры и ход выполнения:**

- 0x0044 становится цветом следующей системной строки. Сам ConColor ничего не печатает.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="entry-api-uo-concolor-2-uoconcolor--2--функция-сценария"></a>
#### 2. UO.ConColor — 2 — функция сценария

**Параметры и ход выполнения:**

- Обычный Print сохраняет свой цвет 0x03B2, а AddToJournal использует заданный 0x0044. Оба сообщения локальные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="entry-api-uo-concolor-3-uoconcolor--3--класс-сценария"></a>
#### 3. UO.ConColor — 3 — класс сценария

**Параметры и ход выполнения:**

- usualHue=0x0440 — явно выбранный обычный цвет, а не прочитанное старое значение. В try используется временный 0x0035; `finally` возвращает usualHue, затем следующая строка снова печатается обычным цветом.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-concolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Параметры:** `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](RU-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-confirmtrade"></a>

[Українська](UO-Commands-05#entry-api-uo-confirmtrade) · [Русский](RU-UO-Commands-05#entry-api-uo-confirmtrade) · [English](EN-UO-Commands-04#entry-api-uo-confirmtrade) · [Deutsch](DE-UO-Commands-04#entry-api-uo-confirmtrade) · [Français](FR-UO-Commands-04#entry-api-uo-confirmtrade) · [Italiano](IT-UO-Commands-04#entry-api-uo-confirmtrade) · [Español](ES-UO-Commands-04#entry-api-uo-confirmtrade) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-confirmtrade) · [日本語](JA-UO-Commands-05#entry-api-uo-confirmtrade) · [한국어](KO-UO-Commands-04#entry-api-uo-confirmtrade)

<a name="entry-api-uo-confirmtrade-uoconfirmtrade"></a>
## UO.ConfirmTrade

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-confirmtrade-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ConfirmTrade(object? tradeNum);
```

Устанавливает собственный флажок согласия в выбранном обмене.

<a name="entry-api-uo-confirmtrade-параметры"></a>
### Параметры

- `tradeNum` — Целое число: текущий номер окна от 1 до TradeCount(). 0 и отрицательные значения недопустимы. Это не serial.

<a name="entry-api-uo-confirmtrade-возвращает"></a>
### Возвращает

int: 1 (условие выполнено) — окно найдено и собственное согласие включено (или уже было включено); 0 (условие не выполнено) — окна нет. Не подтверждает передачу предметов сервером. Повторный вызов не снимает согласие.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-confirmtrade-поведение"></a>
### Поведение

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумеруют окна с 1; TradeContainer/TradeOpponent/TradeName и все формы TradeCheck — с 0. Это явная совместимость данного клиента: внешние справочники разных движков используют разные начала отсчёта.
- Чтение выполняется на игровом потоке по живым окнам текущего мира. Закрытые окна не считаются. Вызовы чтения не отправляют пакетов и не ждут ответа. Порядок UI может меняться при открытии, закрытии и переносе окна наверх; номер не является постоянным идентификатором.
- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

<a name="entry-api-uo-confirmtrade-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-confirmtrade-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-confirmtrade-1-прямое-чтение-или-действие--прямой-скрипт"></a>
#### 1. Прямое чтение или действие — прямой скрипт

**Параметры и ход выполнения:**

- Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер (см. синтаксис этой команды). HEX показывает числовой serial; Convert.ToString — число или строку.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-2-другой-сценарий-и-параметры--функция-сценария"></a>
#### 2. Другой сценарий и параметры — функция сценария

**Параметры и ход выполнения:**

- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-3-полный-помощник-со-всеми-функциями--класс-сценария"></a>
#### 3. Полный помощник со всеми функциями — класс сценария

**Параметры и ход выполнения:**

- Помощник приведён полностью и действительно вызывается из Main. Проверки диапазона/ID снижают риск ошибки, но несколько вызовов не атомарны: окно может смениться между ними. Для действия expectedPartner — сохранённый serial персонажа; это не проверка цены или содержимого обмена.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-confirmtrade-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-confirmtrade-uoconfirmtradetradenum--uoconfirmtradeany"></a>
#### `UO.ConfirmTrade(tradeNum)` — `UO.ConfirmTrade(Any)`

**Параметры:** `tradeNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-0fe7128190519bb8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](RU-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-connectedtime"></a>

[Українська](UO-Commands-05#entry-api-uo-connectedtime) · [Русский](RU-UO-Commands-05#entry-api-uo-connectedtime) · [English](EN-UO-Commands-04#entry-api-uo-connectedtime) · [Deutsch](DE-UO-Commands-04#entry-api-uo-connectedtime) · [Français](FR-UO-Commands-04#entry-api-uo-connectedtime) · [Italiano](IT-UO-Commands-04#entry-api-uo-connectedtime) · [Español](ES-UO-Commands-04#entry-api-uo-connectedtime) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-connectedtime) · [日本語](JA-UO-Commands-05#entry-api-uo-connectedtime) · [한국어](KO-UO-Commands-04#entry-api-uo-connectedtime)

<a name="entry-api-uo-connectedtime-uoconnectedtime"></a>
## UO.ConnectedTime

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-connectedtime-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ConnectedTime();
```

Возвращает календарную отметку последнего успешного входа персонажа в мир. Помогает понять, изменилось ли подключение за время ожидания или паузы, прежде чем продолжать прежнюю задачу.

<a name="entry-api-uo-connectedtime-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-connectedtime-возвращает"></a>
### Возвращает

double: число дней от 1899-12-30, дробная часть — время суток (OLE Automation date). 0 означает, что этот владелец сеанса ещё не входил в мир. После отключения последняя отметка входа сохраняется. Это не bool и не длительность в секундах.

<a name="entry-api-uo-connectedtime-поведение"></a>
### Поведение

- Аргументов нет. История общая для скриптов одного владельца сеанса: поздний запуск, пауза и закрытие IDE не меняют отметки. Новый процесс сеанса начинает новую историю; это не журнал всех подключений.
- Неудачная попытка входа без появления персонажа в мире не считается успешным подключением. Повторные проверки офлайн не меняют время отключения. Для текущего состояния используйте UO.Connected(), а не ненулевую дату.
- Отметки берутся по локальным часам компьютера. Разность, умноженная на 86400, даёт календарные секунды; изменение часов/часового пояса может исказить результат. Для таймаутов используйте монотонный Timer(). Отдельные вызовы не образуют атомарный снимок; одинаковая отметка не является уникальным ID подключения.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

<a name="entry-api-uo-connectedtime-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-connectedtime-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-connectedtime-1-запросить-самый-первый-вход--прямой-скрипт"></a>
#### 1. Запросить самый первый вход — прямой скрипт

**Параметры и ход выполнения:**

- 0 проверяет отсутствие входов именно в этом процессе. Connect использует сохранённый профиль и лишь запрашивает вход. Этот пример намеренно не восстанавливает уже завершённое подключение.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-2-сбросить-ожидаемую-цель-после-нового-входа--функция-сценария"></a>
#### 2. Сбросить ожидаемую цель после нового входа — функция сценария

**Параметры и ход выполнения:**

- 30.0 — бюджет наблюдения в секундах Timer; 250 — интервал UO.Wait в мс. После изменения отметки входа CancelWaitTarget очищает прежнюю отложенную цель. При отсутствии нового входа цикл заканчивается без этого действия.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-3-проверить-подключение-перед-продолжением--класс-сценария"></a>
#### 3. Проверить подключение перед продолжением — класс сценария

**Параметры и ход выполнения:**

- SameConnection(login) возвращает bool. Сохраняем отметку, ждём 500 мс, затем запрещаем продолжение при отсутствии связи или смене входа. Это повторная проверка, а не гарантия будущей доступности сервера.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-connectedtime-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](RU-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryreply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryreply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryreply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryreply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryreply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryreply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryreply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryreply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryreply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryreply)

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreply"></a>
## UO.ConsoleEntryReply

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-consoleentryreply-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConsoleEntryReply(object? text);
```

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryreply-параметры"></a>
### Параметры

- `text` — Значение, преобразуемое в строку. Пустая строка отправляется как пустой ответ.

<a name="entry-api-uo-consoleentryreply-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-consoleentryreply-поведение"></a>
### Поведение

- Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

<a name="entry-api-uo-consoleentryreply-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-consoleentryreply-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-1-ответ-на-prompt--прямой-скрипт"></a>
#### 1. Ответ на prompt — прямой скрипт

**Параметры и ход выполнения:**

- Отправка относится к текущему серверному запросу ввода.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-2-пустой-ответ--функция-сценария"></a>
#### 2. Пустой ответ — функция сценария

**Параметры и ход выполнения:**

- Пустой текст передаётся менеджеру как пустой ответ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryreply-3-ответ-из-переменной--класс-сценария"></a>
#### 3. Ответ из переменной — класс сценария

**Параметры и ход выполнения:**

- Имя переменной не влияет на выбранный формат server prompt.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryreply-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Параметры:** `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-b4d790a925d5619c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](RU-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryunicodereply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryunicodereply)

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-consoleentryunicodereply-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryunicodereply-параметры"></a>
### Параметры

- `text` — Значение, преобразуемое в строку. Пустая строка отправляется как пустой ответ.

<a name="entry-api-uo-consoleentryunicodereply-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-consoleentryunicodereply-поведение"></a>
### Поведение

- Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

<a name="entry-api-uo-consoleentryunicodereply-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-consoleentryunicodereply-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-1-ответ-на-prompt--прямой-скрипт"></a>
#### 1. Ответ на prompt — прямой скрипт

**Параметры и ход выполнения:**

- Отправка относится к текущему серверному запросу ввода.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-2-пустой-ответ--функция-сценария"></a>
#### 2. Пустой ответ — функция сценария

**Параметры и ход выполнения:**

- Пустой текст передаётся менеджеру как пустой ответ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryunicodereply-3-ответ-из-переменной--класс-сценария"></a>
#### 3. Ответ из переменной — класс сценария

**Параметры и ход выполнения:**

- Имя переменной не влияет на выбранный формат server prompt.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryunicodereply-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Параметры:** `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-c42afa26aa1b7747).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](RU-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleprint"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleprint) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleprint) · [English](EN-UO-Commands-04#entry-api-uo-consoleprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleprint) · [Français](FR-UO-Commands-04#entry-api-uo-consoleprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleprint) · [Español](ES-UO-Commands-04#entry-api-uo-consoleprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleprint) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleprint) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleprint)

<a name="entry-api-uo-consoleprint-uoconsoleprint"></a>
## UO.ConsolePrint

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-consoleprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConsolePrint(object? msg);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="entry-api-uo-consoleprint-параметры"></a>
### Параметры

<a name="entry-api-uo-consoleprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="entry-api-uo-consoleprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- Несмотря на Console в имени, это тот же локальный игровой вывод, а не отдельный терминал Windows.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](RU-UO-Commands-26#entry-api-uo-say) · [UO.ConColor](RU-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-consoleprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-consoleprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="entry-api-uo-consoleprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-consoleprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-consoleprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Параметры:** `msg` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](RU-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containerof"></a>

[Українська](UO-Commands-05#entry-api-uo-containerof) · [Русский](RU-UO-Commands-05#entry-api-uo-containerof) · [English](EN-UO-Commands-04#entry-api-uo-containerof) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containerof) · [Français](FR-UO-Commands-04#entry-api-uo-containerof) · [Italiano](IT-UO-Commands-04#entry-api-uo-containerof) · [Español](ES-UO-Commands-04#entry-api-uo-containerof) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containerof) · [日本語](JA-UO-Commands-05#entry-api-uo-containerof) · [한국어](KO-UO-Commands-04#entry-api-uo-containerof)

<a name="entry-api-uo-containerof-uocontainerof"></a>
## UO.ContainerOf

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-containerof-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ContainerOf(object? name);
```

Читает непосредственного родителя предмета.

<a name="entry-api-uo-containerof-параметры"></a>
### Параметры

- `name` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

<a name="entry-api-uo-containerof-возвращает"></a>
### Возвращает

string вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

<a name="entry-api-uo-containerof-поведение"></a>
### Поведение

- Читается поле Container локального предмета, без рекурсивного обхода и обращения к серверу. Проверяйте Exists до интерпретации нулевого результата. Ground использует два допустимых представления.

<a name="entry-api-uo-containerof-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-containerof-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="entry-api-uo-containerof-1-узнать-контейнер-предмета--прямой-скрипт"></a>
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

<a name="entry-api-uo-containerof-2-узнать-владельца-рюкзака--функция-сценария"></a>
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

<a name="entry-api-uo-containerof-3-проверить-предмет-на-земле--класс-сценария"></a>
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
<a name="entry-api-uo-containerof-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Параметры:** `name` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](RU-Runtime-Helpers-4#helper-41e73c232bfdd3f0).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](RU-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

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


<a name="entry-api-uo-containeroff"></a>

[Українська](UO-Commands-05#entry-api-uo-containeroff) · [Русский](RU-UO-Commands-05#entry-api-uo-containeroff) · [English](EN-UO-Commands-04#entry-api-uo-containeroff) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containeroff) · [Français](FR-UO-Commands-04#entry-api-uo-containeroff) · [Italiano](IT-UO-Commands-04#entry-api-uo-containeroff) · [Español](ES-UO-Commands-04#entry-api-uo-containeroff) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containeroff) · [日本語](JA-UO-Commands-05#entry-api-uo-containeroff) · [한국어](KO-UO-Commands-04#entry-api-uo-containeroff)

<a name="entry-api-uo-containeroff-uocontaineroff"></a>
## UO.ContainerOff

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-containeroff-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ContainerOff();
```

Сбрасывает назначенный получающий контейнер runtime.

<a name="entry-api-uo-containeroff-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-containeroff-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-containeroff-поведение"></a>
### Поведение

- Вызывает UnsetReceivingContainer и записывает State.ReceivingContainer=0. Следующие операции Grab без явного назначения используют рюкзак, если он доступен. Предметы не перемещаются и окно контейнера не закрывается.

<a name="entry-api-uo-containeroff-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-containeroff-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-1-сбросить-назначение--прямой-скрипт"></a>
#### 1. Сбросить назначение — прямой скрипт

**Параметры и ход выполнения:**

- Состояние ReceivingContainer становится 0.

```csharp
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-2-сброс-после-назначения--функция-сценария"></a>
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

<a name="entry-api-uo-containeroff-3-повторный-сброс--класс-сценария"></a>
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
<a name="entry-api-uo-containeroff-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](RU-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-convertintegertoflags"></a>

[Українська](UO-Commands-05#entry-api-uo-convertintegertoflags) · [Русский](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) · [English](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Deutsch](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Français](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Italiano](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Español](ES-UO-Commands-04#entry-api-uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) · [日本語](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) · [한국어](KO-UO-Commands-05#entry-api-uo-convertintegertoflags)

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-convertintegertoflags-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

Разбирает числовую маску tile flags в массив имён перечисления TileFlag.

<a name="entry-api-uo-convertintegertoflags-параметры"></a>
### Параметры

- `group` — int: только 1 или 2 включают преобразование; любое другое значение даёт пустой массив.
- `value` — Маска, которую Arg преобразует в знаковый 32-битный int, затем bridge приводит к ulong. Для высоких 64-битных флагов эта форма не сохраняет полную маску.

<a name="entry-api-uo-convertintegertoflags-возвращает"></a>
### Возвращает

Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0 даёт пустой массив.

<a name="entry-api-uo-convertintegertoflags-поведение"></a>
### Поведение

- Group 1 и 2 используют один и тот же Enum.GetValues<TileFlag>, а не разные каталоги. Это локальное преобразование маски; данные tiledata не запрашиваются.
- API-регистрация использует object?, но диспетчер Arg(1) передаёт int. Отрицательный int sign-extends при приведении к ulong. GetTileFlags также возвращает лишь младшие 32 бита как signed int: эта совместимая пара не предоставляет полный 64-битный контракт tiledata.

<a name="entry-api-uo-convertintegertoflags-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-convertintegertoflags-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-convertintegertoflags-1-нулевая-маска--прямой-скрипт"></a>
#### 1. Нулевая маска — прямой скрипт

**Параметры и ход выполнения:**

- Ни один ненулевой flag не присутствует в маске 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-2-маска-низшего-бита--функция-сценария"></a>
#### 2. Маска низшего бита — функция сценария

**Параметры и ход выполнения:**

- Массив содержит реальные имена TileFlag выбранной маски.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-3-неверная-группа--класс-сценария"></a>
#### 3. Неверная группа — класс сценария

**Параметры и ход выполнения:**

- Группа 0 не принята этой командой и возвращает пустой массив.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-convertintegertoflags-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**Параметры:** `group` (Any), `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-065d99dba11b5a67).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](RU-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-count-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Выполняет поиск и суммирует единицы найденных предметов.

<a name="entry-api-uo-count-параметры"></a>
### Параметры

- `type` — Graphic/type предмета (например 0x0EED), не serial. -1 или 0xFFFF — любой type.
- `color` — Hue предмета; -1 или 0xFFFF — любой цвет. В Count(type) и CountGround(type) по умолчанию -1.
- `container` — В Count(type,color,container): my или числовой -1 — все предметы, корневой владелец которых self (включая экипировку и вложенные сумки); backpack/serial — содержимое указанного контейнера рекурсивно; UO.Ground(), явные 0/"0", ground или 1 — предметы и Mobile на земле. В CountEx числовой -1 и 0xFFFFFFFF тоже означают землю, а конкретный serial — только прямое содержимое. CountEx принимает backpack и имена AddObject; неизвестное имя вызывает ошибку скрипта. Проверяйте полученный serial до вызова: явный ноль выбирает землю, а не отсутствующий контейнер.

<a name="entry-api-uo-count-возвращает"></a>
### Возвращает

int — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount, FindFullQuantity и GetFoundItems.

<a name="entry-api-uo-count-поведение"></a>
### Поведение

- Count с одним или двумя аргументами ищет принадлежащие self предметы, включая экипировку и вложенные сумки. CountGround всегда ищет землю, включая подходящие Mobile, но исключая self.
- Count(type,color,serial) обходит вложенные сумки, CountEx(type,color,serial) — только прямое содержимое. Ограничения FindDistance/FindVertical применяются к земле; Ignore применяется к найденным объектам.
- Результат зависит от уже полученного содержимого контейнеров. Автоматического открытия и серверного запроса полного инвентаря нет.

<a name="entry-api-uo-count-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-count-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-посчитать-единицы-золота--прямой-скрипт"></a>
#### 1. Посчитать единицы золота — прямой скрипт

**Параметры и ход выполнения:**

- type=0x0EED, color=-1. Область — рюкзак; учитывайте различие рекурсивности Count/CountEx.
- Одна стопка из 1000 даст units=1000, не 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-показать-единицы-и-число-объектов-отдельно--функция-сценария"></a>
#### 2. Показать единицы и число объектов отдельно — функция сценария

**Параметры и ход выполнения:**

- FindCount читается сразу после Count, до другого поиска.
- Две стопки по 50 дают 2 items и 100 units.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-продолжать-только-при-достаточном-количестве--класс-сценария"></a>
#### 3. Продолжать только при достаточном количестве — класс сценария

**Параметры и ход выполнения:**

- 100 — порог единиц в этом примере.
- Это проверка снимка данных, не резервирование предметов. Между проверкой и переносом количество может измениться.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**Параметры:** `type` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**Параметры:** `type` (Any), `color` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**Параметры:** `type` (Any), `color` (Any), `container` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](RU-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](RU-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-countground-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Выполняет поиск и суммирует единицы найденных предметов.

<a name="entry-api-uo-countground-параметры"></a>
### Параметры

- `type` — Graphic/type предмета (например 0x0EED), не serial. -1 или 0xFFFF — любой type.
- `color` — Hue предмета; -1 или 0xFFFF — любой цвет. В Count(type) и CountGround(type) по умолчанию -1.

<a name="entry-api-uo-countground-возвращает"></a>
### Возвращает

int — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount, FindFullQuantity и GetFoundItems.

<a name="entry-api-uo-countground-поведение"></a>
### Поведение

- Count с одним или двумя аргументами ищет принадлежащие self предметы, включая экипировку и вложенные сумки. CountGround всегда ищет землю, включая подходящие Mobile, но исключая self.
- Count(type,color,serial) обходит вложенные сумки, CountEx(type,color,serial) — только прямое содержимое. Ограничения FindDistance/FindVertical применяются к земле; Ignore применяется к найденным объектам.
- Результат зависит от уже полученного содержимого контейнеров. Автоматического открытия и серверного запроса полного инвентаря нет.

<a name="entry-api-uo-countground-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-countground-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-посчитать-единицы-золота--прямой-скрипт"></a>
#### 1. Посчитать единицы золота — прямой скрипт

**Параметры и ход выполнения:**

- type=0x0EED, color=-1. Область — земля рядом с персонажем.
- Одна стопка из 1000 даст units=1000, не 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-показать-единицы-и-число-объектов-отдельно--функция-сценария"></a>
#### 2. Показать единицы и число объектов отдельно — функция сценария

**Параметры и ход выполнения:**

- FindCount читается сразу после Count, до другого поиска.
- Две стопки по 50 дают 2 items и 100 units.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-продолжать-только-при-достаточном-количестве--класс-сценария"></a>
#### 3. Продолжать только при достаточном количестве — класс сценария

**Параметры и ход выполнения:**

- 100 — порог единиц в этом примере.
- Это проверка снимка данных, не резервирование предметов. Между проверкой и переносом количество может измениться.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**Параметры:** `type` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](RU-Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](RU-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**Параметры:** `type` (Any), `color` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](RU-Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](RU-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-date"></a>

[Українська](UO-Commands-05#entry-api-uo-date) · [Русский](RU-UO-Commands-05#entry-api-uo-date) · [English](EN-UO-Commands-04#entry-api-uo-date) · [Deutsch](DE-UO-Commands-05#entry-api-uo-date) · [Français](FR-UO-Commands-05#entry-api-uo-date) · [Italiano](IT-UO-Commands-05#entry-api-uo-date) · [Español](ES-UO-Commands-05#entry-api-uo-date) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-date) · [日本語](JA-UO-Commands-05#entry-api-uo-date) · [한국어](KO-UO-Commands-05#entry-api-uo-date)

<a name="entry-api-uo-date-uodate"></a>
## UO.Date

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-date-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Date();
```

Читает местную календарную дату компьютера числом YYMMDD. Удобна для названия дневной серии действий или обнаружения смены даты.

<a name="entry-api-uo-date-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-date-возвращает"></a>
### Возвращает

int YYMMDD: 2026-09-30 -> 260930. Разделителей и сохраняемых начальных нулей нет. Это не длительность, не Unix-время и не true/false.

<a name="entry-api-uo-date-поведение"></a>
### Поведение

- Параметров нет, форм с аргументами нет. Пустые скобки только читают время: вызов не ждёт, не запускает таймер и не отправляет пакеты в игру.
- RealTimeSource.Now читает DateTime.Now: местную дату/время компьютера, не UTC, не время шарда и не игровые часы. Часовой пояс, летнее время и ручной перевод часов влияют на результат. Каждый вызов фиксирует отдельный момент.
- Сохраняются только две последние цифры года: и 2000-01-01, и 2100-01-01 дают 101. Разные столетия не различаются. Отдельные вызовы Date и Time могут попасть по разные стороны полуночи.
- Не вычитайте календарные коды для расчёта задержки. Используйте Timer() и две отметки одного запуска. Календарные часы могут перевестись назад.

<a name="entry-api-uo-date-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-date-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Date();
UO.Print("Date: " + Convert.ToString(result));
```

<a name="entry-api-uo-date-1-назвать-дневную-серию-сбора-ресурсов--прямой-скрипт"></a>
#### 1. Назвать дневную серию сбора ресурсов — прямой скрипт

**Параметры и ход выполнения:**

- Результат вызова без параметров сохраняется один раз. sessionLabel — строка вроде harvest-260930. Print только показывает название: файл не создаётся, сбор ресурсов не запускается.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

<a name="entry-api-uo-date-2-завершить-серию-при-смене-местного-дня--функция-сценария"></a>
#### 2. Завершить серию при смене местного дня — функция сценария

**Параметры и ход выполнения:**

- originalDate хранит исходную дату. Timer ограничивает наблюдение 60 секундами, UO.Wait(1000) даёт проверку примерно раз в секунду. Смена даты завершает Main. Пример не ждёт полуночи бесконечно и не утверждает, что сменился день на сервере.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-date-3-выделить-год-месяц-и-день--класс-сценария"></a>
#### 3. Выделить год, месяц и день — класс сценария

**Параметры и ход выполнения:**

- MonthPart(stamp) показана целиком: деление с округлением вниз и MOD 100 извлекают месяц. day — две последние цифры; shortYear — неполный год. Для 260930 получаются 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-date-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-date-uodate--uodate"></a>
#### `UO.Date()` — `UO.Date()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Date`](RU-Runtime-Helpers-7#helper-7f10b330acaf02c0).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dead"></a>

[Українська](UO-Commands-05#entry-api-uo-dead) · [Русский](RU-UO-Commands-05#entry-api-uo-dead) · [English](EN-UO-Commands-04#entry-api-uo-dead) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dead) · [Français](FR-UO-Commands-05#entry-api-uo-dead) · [Italiano](IT-UO-Commands-05#entry-api-uo-dead) · [Español](ES-UO-Commands-05#entry-api-uo-dead) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dead) · [日本語](JA-UO-Commands-05#entry-api-uo-dead) · [한국어](KO-UO-Commands-05#entry-api-uo-dead)

<a name="entry-api-uo-dead-uodead"></a>
## UO.Dead

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-dead-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Проверяет смерть персонажа.

<a name="entry-api-uo-dead-параметры"></a>
### Параметры

- `id` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="entry-api-uo-dead-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — mobile имеет IsDead, 0 — признака нет или mobile отсутствует. HP=0 само по себе не означает смерть.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-dead-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="entry-api-uo-dead-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-dead-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="entry-api-uo-dead-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

```csharp
var active = UO.Dead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dead-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](RU-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="entry-api-uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](RU-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletefindlist"></a>

[Українська](UO-Commands-05#entry-api-uo-deletefindlist) · [Русский](RU-UO-Commands-05#entry-api-uo-deletefindlist) · [English](EN-UO-Commands-04#entry-api-uo-deletefindlist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletefindlist) · [Français](FR-UO-Commands-05#entry-api-uo-deletefindlist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletefindlist) · [Español](ES-UO-Commands-05#entry-api-uo-deletefindlist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) · [日本語](JA-UO-Commands-05#entry-api-uo-deletefindlist) · [한국어](KO-UO-Commands-05#entry-api-uo-deletefindlist)

<a name="entry-api-uo-deletefindlist-uodeletefindlist"></a>
## UO.DeleteFindList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-deletefindlist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.

<a name="entry-api-uo-deletefindlist-параметры"></a>
### Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов.
- `type` — Graphic/type предмета либо body mobile, а не его serial. Обычно int 0..65535, включая 0x0EED; -1 или 0xFFFF означают любой type при поиске. Указывайте одно значение на запись. Несколько типов добавляются отдельными вызовами. Для удаления сравнивается текст поля; пропуск удаляет все записи имени.
- `color` — Hue предмета/тела, не RGB. int 0..65535; 0 — обычный hue 0, -1 или 0xFFFF — любой. В AddFindList пропуск color означает любой hue при поиске. Для удаления это буквальное поле, не wildcard: -1 удаляет только записи с явно сохранённым -1. Пропуск color удаляет все записи list/type независимо от hue.

<a name="entry-api-uo-deletefindlist-возвращает"></a>
### Возвращает

void: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на true/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

<a name="entry-api-uo-deletefindlist-поведение"></a>
### Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- DeleteFindList(list,type,-1) не удаляет двухпараметрическую запись AddFindList(list,type): у неё нет третьего поля. Совпавшие дубликаты удаляются все; несуществующее совпадение ничего не меняет.

<a name="entry-api-uo-deletefindlist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-deletefindlist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="entry-api-uo-deletefindlist-1-исключить-все-окраски-одного-типа--прямой-скрипт"></a>
#### 1. Исключить все окраски одного типа — прямой скрипт

**Параметры и ход выполнения:**

- Два аргумента удаляют обе записи золота: и любой hue, и hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-deletefindlist-2-убрать-только-один-hue--функция-сценария"></a>
#### 2. Убрать только один hue — функция сценария

**Параметры и ход выполнения:**

- Три аргумента: colors, graphic золота, конкретный hue. Остаётся только hue 0. В других наборах такой graphic не удаляется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-deletefindlist-3-удалить-набор-целиком-и-создать-замену--класс-сценария"></a>
#### 3. Удалить набор целиком и создать замену — класс сценария

**Параметры и ход выполнения:**

- Один аргумент удаляет все записи old. Если правила задавались строкой "0x0190", удаляйте той же строкой либо удалите набор по имени.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletefindlist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**Параметры:** `list` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](RU-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**Параметры:** `list` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](RU-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**Параметры:** `list` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](RU-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


