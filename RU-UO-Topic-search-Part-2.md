[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# Поиск — 2

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## Части справочника

[1](RU-UO-Topic-search) · [2](RU-UO-Topic-search-Part-2)

## Полное описание команд

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uo-ignore) · [Русский](RU-UO-Topic-search-Part-2#uo-ignore) · [English](EN-UO-Topic-search-Part-2#uo-ignore) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignore) · [Français](FR-UO-Topic-search-Part-2#uo-ignore) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignore) · [Español](ES-UO-Topic-search-Part-2#uo-ignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [日本語](JA-UO-Topic-search-Part-2#uo-ignore) · [한국어](KO-UO-Topic-search-Part-2#uo-ignore)

<a name="uo-ignore-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Добавляет или удаляет serial в обычном списке игнорирования поиска.

<a name="uo-ignore-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `stateValue` — Необязательный режим. Число 0 выключает, ненулевое включает. Строки "off", "false" (без учёта регистра) и ровно "0" выключают; любая другая строка включает. Без аргумента режима — добавить.

<a name="uo-ignore-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-ignore-поведение"></a>
### Поведение

- Ignore(id) вызывает bridge.Ignore(serial), добавляющий serial в State.IgnoredSerials. Ignore(id,stateValue) выбирает Ignore либо Unignore. Нельзя считать любую непустую строку истинной: перечисленные выключающие слова обрабатываются отдельно.
- Это фильтр поиска, не скрытие и не удаление объекта. Именованные фильтры типов AddIgnoreList хранятся отдельно.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-ignore-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ignore-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Добавляет или удаляет serial в обычном списке игнорирования поиска.

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Ignore(id) вызывает bridge.Ignore(serial), добавляющий serial в State.IgnoredSerials. Ignore(id,stateValue) выбирает Ignore либо Unignore. Нельзя считать любую непустую строку истинной: перечисленные выключающие слова обрабатываются отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="uo-ignore-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это фильтр поиска, не скрытие и не удаление объекта. Именованные фильтры типов AddIgnoreList хранятся отдельно.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uo-ignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uo-ignoreoff) · [English](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [Français](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignoreoff) · [Español](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uo-ignoreoff)

<a name="uo-ignoreoff-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.IgnoreOff(object? arg0);
```

Убирает один serial из обычного списка игнорирования.

<a name="uo-ignoreoff-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

<a name="uo-ignoreoff-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-ignoreoff-поведение"></a>
### Поведение

- Bridge.Unignore удаляет ID из State.IgnoredSerials. Другие serial и именованные фильтры AddIgnoreList не очищаются; предметы не удаляются из мира.
- Локальное изменение фильтра поиска; пакеты не отправляются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-ignoreoff-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ignoreoff-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Убирает один serial из обычного списка игнорирования.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.Unignore удаляет ID из State.IgnoredSerials. Другие serial и именованные фильтры AddIgnoreList не очищаются; предметы не удаляются из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Локальное изменение фильтра поиска; пакеты не отправляются.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uo-ignorereset) · [Русский](RU-UO-Topic-search-Part-2#uo-ignorereset) · [English](EN-UO-Topic-search-Part-2#uo-ignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignorereset) · [Français](FR-UO-Topic-search-Part-2#uo-ignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignorereset) · [Español](ES-UO-Topic-search-Part-2#uo-ignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [日本語](JA-UO-Topic-search-Part-2#uo-ignorereset) · [한국어](KO-UO-Topic-search-Part-2#uo-ignorereset)

<a name="uo-ignorereset-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.IgnoreReset();
```

Очищает обычный список игнорируемых serial.

<a name="uo-ignorereset-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-ignorereset-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-ignorereset-поведение"></a>
### Поведение

- Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.
- Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-ignorereset-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ignorereset-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Очищает обычный список игнорируемых serial.

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

[Українська](UO-Topic-search-Part-2#uo-infofindlist) · [Русский](RU-UO-Topic-search-Part-2#uo-infofindlist) · [English](EN-UO-Topic-search-Part-2#uo-infofindlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-infofindlist) · [Français](FR-UO-Topic-search-Part-2#uo-infofindlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-infofindlist) · [Español](ES-UO-Topic-search-Part-2#uo-infofindlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [日本語](JA-UO-Topic-search-Part-2#uo-infofindlist) · [한국어](KO-UO-Topic-search-Part-2#uo-infofindlist)

<a name="uo-infofindlist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.InfoFindList();
```

Выводит сохранённые определения AddFindList в локальный журнал клиента. Полезна для проверки имени, порядка, type и hue после добавления или удаления правил. Не показывает объекты, найденные в мире.

<a name="uo-infofindlist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-infofindlist-возвращает"></a>
### Возвращает

void: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на true/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

<a name="uo-infofindlist-поведение"></a>
### Поведение

- Не принимает аргументов; печатает все наборы текущего runtime одной строкой.
- В записи list|type|color цвет отсутствует, если AddFindList вызывали с двумя аргументами. Между записями используется " | ". Числовые литералы отображаются десятичным текстом; порядок соответствует добавлению.
- Не запускает FindList и не меняет FindItem/FindCount. Для пустого хранилища в канал сообщений передаётся пустая строка; это не явное сообщение "список пуст".
- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-infofindlist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-infofindlist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.InfoFindList");
UO.InfoFindList();
```

<a name="uo-infofindlist-1-проверить-созданные-правила--прямой-скрипт"></a>
#### 1. Проверить созданные правила — прямой скрипт

**Параметры и ход выполнения:**

- Для этого набора видна строка loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Это type, а не serial найденной вещи.

```csharp
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-infofindlist-2-сравнить-определения-до-и-после-удаления--функция-сценария"></a>
#### 2. Сравнить определения до и после удаления — функция сценария

**Параметры и ход выполнения:**

- Вывод Before/After позволяет увидеть удаление только одной окраски; другие именованные наборы также будут показаны, если существуют.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("check");
    UO.AddFindList("check", 0x0EED, 0);
    UO.AddFindList("check", 0x0EED, 0x0044);
    UO.Print("Before:");
    UO.InfoFindList();
    UO.DeleteFindList("check", 0x0EED, 0x0044);
    UO.Print("After:");
    UO.InfoFindList();
    return null;
}
```

<a name="uo-infofindlist-3-различить-правила-и-фактическое-наличие-вещей--класс-сценария"></a>
#### 3. Различить правила и фактическое наличие вещей — класс сценария

**Параметры и ход выполнения:**

- Наличие строки stock|3821 подтверждает правило, но не наличие золота. Количество serial и сумма единиц читаются после успешного поиска.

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
        UO.ClearFindList("stock");
        UO.AddFindList("stock", 0x0EED);
        UO.InfoFindList();
        var first = UO.FindList("stock", "backpack");
        if (Truth(first == ""))
        {
            UO.Print("Rule exists, but no matching item is loaded");
        }
        else
        {
            UO.Print("Objects: " + Convert.ToString(UO.FindCount()));
            UO.Print("Units: " + Convert.ToString(UO.FindFullQuantity()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uo-mfgi) · [Русский](RU-UO-Topic-search-Part-2#uo-mfgi) · [English](EN-UO-Topic-search-Part-2#uo-mfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uo-mfgi) · [Français](FR-UO-Topic-search-Part-2#uo-mfgi) · [Italiano](IT-UO-Topic-search-Part-2#uo-mfgi) · [Español](ES-UO-Topic-search-Part-2#uo-mfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-mfgi) · [日本語](JA-UO-Topic-search-Part-2#uo-mfgi) · [한국어](KO-UO-Topic-search-Part-2#uo-mfgi)

<a name="uo-mfgi-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MFGI();
```

Печатает текущий список результатов поиска.

<a name="uo-mfgi-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-mfgi-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-mfgi-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias читает GetFoundItems, форматирует каждый serial как 0xXXXXXXXX и соединяет строки разделителем " | ". Новый поиск не выполняется; пустой список даёт пустую строку.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-mfgi-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-mfgi-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает текущий список результатов поиска.

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias читает GetFoundItems, форматирует каждый serial как 0xXXXXXXXX и соединяет строки разделителем " | ". Новый поиск не выполняется; пустой список даёт пустую строку.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uo-selectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-selectignorelist) · [English](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-selectignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-selectignorelist)

<a name="uo-selectignorelist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SelectIgnoreList(object? arg0);
```

Переключает активный именованный фильтр поиска. Полезно менять набор исключений между добычей, сортировкой и выбором цели без удаления сохранённых правил. Сам поиск эта команда не выполняет.

<a name="uo-selectignorelist-параметры"></a>
### Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList. Здесь допустима также пустая строка "": отключить именованные правила.

<a name="uo-selectignorelist-возвращает"></a>
### Возвращает

void — значения нет. Используйте отдельной строкой без var result = и без проверки =true. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

<a name="uo-selectignorelist-поведение"></a>
### Поведение

- Несуществующее имя выбирает пустой фильтр. Поздний AddIgnoreList с этим именем начнёт действовать в следующих поисках. Обычные Ignore(serial) продолжают действовать при любом выборе.
- Именованный список содержит правила graphic/type + hue, а обычный Ignore содержит конкретные serial. Это разные фильтры: они объединяются при поддерживающем их поиске. Объекты остаются видимыми и доступными прямому UseObject/MoveItem; это не Hide и не запрет действий.
- Имя списка не учитывает регистр; пробелы по краям удаляются. Активен один именованный список, первоначально default. AddIgnoreList не выбирает его автоматически. SelectIgnoreList("") отключает только именованный фильтр.
- Правила действуют на новые поиски, включая предметы, загруженные ПОСЛЕ их добавления. Уже полученный массив и предыдущий результат FindCount не пересчитываются до нового поиска. Не выбирайте список с правилом -1,-1, если не хотите исключить всё.
- Фильтр учитывают FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx и расширенные выборки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, где он предусмотрен, обходит и serial, и type/hue. Полное перечисление GetContent/GetEquipment, GetWorldItems() без аргументов и словесный FindMobile(human,near,...) не используют эти правила.
- GetIgnoreList возвращает только явно добавленные serial; строки именованного списка в этот массив не входят. IgnoreReset очищает весь serial-фильтр, IgnoreOff(serial) снимает одно serial-исключение; именованные правила сохраняются. ClearIgnoreList() без аргументов очищает оба вида.
- Состояние принадлежит общему состоянию скриптов профиля клиента; изменение влияет на другие скрипты с этим состоянием. Настройки входят в сохраняемый снимок. После изменения правил другой скрипт может уже выполнять поиск со снятым ранее снимком — следующий поиск увидит обновление.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-selectignorelist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-selectignorelist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1-переключить-режим-сортировки--прямой-скрипт"></a>
#### 1. Переключить режим сортировки — прямой скрипт

**Параметры и ход выполнения:**

- SORT и sort — один список. Поиск выбирает первый разрешённый объект рюкзака; сохранение имени не переносит его.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2-выключить-правила-type-сохранив-сами-наборы--функция-сценария"></a>
#### 2. Выключить правила type, сохранив сами наборы — функция сценария

**Параметры и ход выполнения:**

- Пустая строка отключает только именованный фильтр. Чтобы позже восстановить его, снова передайте имя набора.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3-подготовить-фильтр-уже-после-выбора-имени--класс-сценария"></a>
#### 3. Подготовить фильтр уже после выбора имени — класс сценария

**Параметры и ход выполнения:**

- До добавления правила later пуст. После добавления ни одна стопка золота не проходит следующий поиск, даже если она только что появилась.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uo-setbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [English](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [Français](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [Español](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadlocation)

<a name="uo-setbadlocation-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Добавляет X/Y в список запрещённых клеток для следующих маршрутов MoveXY, NewMoveXY, MoveXYZ, PMove и запросов GetPathArray/GetPathArray3D.

<a name="uo-setbadlocation-параметры"></a>
### Параметры

- `X` — Мировой X исключаемой клетки.
- `Y` — Мировой Y исключаемой клетки.

<a name="uo-setbadlocation-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-setbadlocation-поведение"></a>
### Поведение

- Ключ состоит из X/Y, без карты и Z. Координаты должны быть целыми в пределах 0..65535; выход за диапазон вызывает ошибку скрипта.
- Запреты относятся к runtime вызвавшего скрипта. Новый маршрут или запрос получает их снимок. Уже идущий маршрут сохраняет свой снимок, включая внутренний перерасчёт. После изменения списка запустите новый маршрут.
- Это не изменение карты: обычное ручное движение и маршруты другого runtime не получают этот запрет. Исходную клетку можно покинуть, даже если она отмечена запрещённой.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-setbadlocation-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setbadlocation-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1-исключить-соседнюю-клетку-из-расчёта--прямой-скрипт"></a>
#### 1. Исключить соседнюю клетку из расчёта — прямой скрипт

**Параметры и ход выполнения:**

- X/Y — клетка восточнее персонажа.
- Если возможен обход, возвращается другой полный путь; персонаж не двигается.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-добавить-две-клетки--функция-сценария"></a>
#### 2. Добавить две клетки — функция сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет одну пару X/Y.
- Повтор пары не создаёт второй отдельный запрет; Z не является параметром.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3-задать-известное-препятствие-в-соседней-клетке--класс-сценария"></a>
#### 3. Задать известное препятствие в соседней клетке — класс сценария

**Параметры и ход выполнения:**

- Координаты замените реально непроходимой клеткой. Команда настраивает локальные данные маршрута и не создаёт объект в мире.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uo-setbadobject) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadobject) · [English](EN-UO-Topic-search-Part-2#uo-setbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadobject) · [Français](FR-UO-Topic-search-Part-2#uo-setbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadobject) · [Español](ES-UO-Topic-search-Part-2#uo-setbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadobject) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadobject)

<a name="uo-setbadobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Исключает из следующих маршрутов и запросов пути клетки вокруг загруженных предметов мира, выбранных по graphic и hue.

<a name="uo-setbadobject-параметры"></a>
### Параметры

- `ObjType` — Graphic/type предмета, 0..65535. 0xFFFF или -1 разрешает любой тип. Это не serial конкретного экземпляра.
- `Color` — Hue предмета, 0..65535. 0xFFFF или -1 разрешает любой цвет; 0 означает именно hue 0.
- `Radius` — Радиус в клетках, 0..255 включительно. 0 исключает клетку предмета. R исключает квадрат max(abs(dx),abs(dy)) <= R вокруг него, включая диагональные клетки.

<a name="uo-setbadobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-setbadobject-поведение"></a>
### Поведение

- Параметры обязательны. Неподходящий диапазон вызывает ошибку скрипта, а не молчаливое усечение числа.
- Правила накапливаются в текущем runtime. Совпавшие правила объединяются: для одного предмета применяется наибольший радиус. ClearBadObjectList удаляет все эти правила.
- Учитываются загруженные динамические предметы с Container=0, включая доступные клиенту двери. Предметы внутри контейнеров, NPC и статика карты этим фильтром не выбираются. Для персонажей используйте avoidMobiles, для отдельных клеток — SetBadLocation.
- При начале MoveXY/NewMoveXY/MoveXYZ/PMove либо GetPathArray/GetPathArray3D создаётся снимок правил и положений предметов. Дальнейшие изменения мира и списка не меняют этот снимок; новый запуск получает новые данные.
- Фильтр не отправляет ничего серверу, не заставляет закрытый контейнер загрузить содержимое и не меняет ручное движение. Правила X/Y не имеют отдельного ограничения по Z.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-setbadobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setbadobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1-обойти-предметы-определённого-типа--прямой-скрипт"></a>
#### 1. Обойти предметы определённого типа — прямой скрипт

**Параметры и ход выполнения:**

- ObjType=0x398C — пример graphic: замените типом препятствия на своём сервере. Color=0xFFFF выбирает любой цвет; Radius=1 исключает квадрат 3×3 вокруг каждого подходящего предмета.
- NewMoveXY идёт на пять клеток восточнее, с точными X/Y, пешком, без callback и с timeout=5000 мс. ok=1 означает достижение цели; 0 не подтверждает обход.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2-проверить-путь-с-точным-цветом-без-движения--функция-сценария"></a>
#### 2. Проверить путь с точным цветом без движения — функция сценария

**Параметры и ход выполнения:**

- Color=0x0044 выбирает только этот hue, а Radius=0 исключает только занятую предметом клетку. ClearBadObjectList удаляет прежние правила типа и цвета.
- GetPathArray возвращает записи [x,y,z], включая исходную точку. Пустой массив означает отсутствие полного пути при текущих ограничениях. Персонаж остаётся на месте.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3-временно-исключить-клетки-любых-предметов-мира--класс-сценария"></a>
#### 3. Временно исключить клетки любых предметов мира — класс сценария

**Параметры и ход выполнения:**

- ObjType=-1 и Color=-1 — оба wildcard. Radius=0 исключает клетки всех загруженных предметов мира, но не NPC и не содержимое сумок.
- Очистка действует на будущие запросы. Уже полученный path сохраняется; это массив координат, а не активный маршрут.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
