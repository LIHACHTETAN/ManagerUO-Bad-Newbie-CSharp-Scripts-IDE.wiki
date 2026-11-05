[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Меню та контекстні меню

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Вибір пунктів звичайного й контекстного меню та відповідь на запит введення тексту. Це різні види запитів: номер пункту потрібно брати з потрібного меню.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Автоматична відповідь у меню | [UO.AutoMenu](UO-Topic-menus-context-menus#uoautomenu) |
| Очікувана відповідь у меню | [UO.WaitMenu](UO-Topic-menus-context-menus#uowaitmenu-1) |
| Обробники меню | [UO.MenuHookPresent](UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.CancelAllMenuHooks](UO-Topic-menus-context-menus#uocancelallmenuhooks) |
| Пункти меню | [UO.GetMenuItems](UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](UO-Topic-menus-context-menus#uogetlastmenuitems) |
| Скасування меню | [UO.CancelMenu](UO-Topic-menus-context-menus#uocancelmenu) |
| Контекстне меню | [UO.GetContextMenu](UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.ClearContextMenu](UO-Topic-menus-context-menus#uoclearcontextmenu) |
| Запит контекстного меню | [UO.RequestContextMenu](UO-Topic-menus-context-menus#uorequestcontextmenu-1) |
| Обробники контекстного меню | [UO.SetContextMenuHook](UO-Topic-menus-context-menus#uosetcontextmenuhook) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Меню

[UO.AutoMenu](UO-Topic-menus-context-menus#uoautomenu) · [UO.WaitMenu](UO-Topic-menus-context-menus#uowaitmenu-1) · [UO.GetMenuItems](UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](UO-Topic-menus-context-menus#uogetlastmenuitems) · [UO.MenuHookPresent](UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.MenuPresent](UO-Topic-menus-context-menus#uomenupresent) · [UO.CancelAllMenuHooks](UO-Topic-menus-context-menus#uocancelallmenuhooks) · [UO.CancelMenu](UO-Topic-menus-context-menus#uocancelmenu) · [UO.CloseMenu](UO-Topic-menus-context-menus#uoclosemenu) · [UO.WaitingForMenu](UO-Topic-menus-context-menus#uowaitingformenu) · [UO.WaitingMenu](UO-Topic-menus-context-menus#uowaitingmenu)

### Контекстне меню

[UO.GetContextMenu](UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.RequestContextMenu](UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [UO.SetContextMenuHook](UO-Topic-menus-context-menus#uosetcontextmenuhook) · [UO.ClearContextMenu](UO-Topic-menus-context-menus#uoclearcontextmenu)

### Введення тексту

[UO.WaitTextEntry](UO-Topic-menus-context-menus#uowaittextentry) · [UO.ConsoleEntryReply](UO-Topic-menus-context-menus#uoconsoleentryreply) · [UO.ConsoleEntryUnicodeReply](UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.RequestContextMenu

[Параметри, результат та всі сценарії](UO-Topic-menus-context-menus#uorequestcontextmenu-1)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Параметри, результат та всі сценарії](UO-Topic-menus-context-menus#uowaitmenu-1)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## Повний опис команд

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uoautomenu) · [Русский](RU-UO-Topic-menus-context-menus#uoautomenu) · [English](EN-UO-Topic-menus-context-menus#uoautomenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoautomenu) · [Français](FR-UO-Topic-menus-context-menus#uoautomenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoautomenu) · [Español](ES-UO-Topic-menus-context-menus#uoautomenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoautomenu) · [日本語](JA-UO-Topic-menus-context-menus#uoautomenu) · [한국어](KO-UO-Topic-menus-context-menus#uoautomenu)

<a name="uo-automenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

Реєструє постійний menu hook: з появою серверного меню з підписом клієнт вибирає відповідний пункт. Виклик не відкриває меню і не чекає на нього синхронно.

<a name="uo-automenu-параметри"></a>
### Параметри

- `prompt` — підстроювання заголовка серверного меню.
- `choice` — підстроювання підпису пункту меню.

<a name="uo-automenu-повернене-значення"></a>
### Повернене значення

`void`. Виклик лише реєструє hook і не повідомляє, чи знайдено меню чи успішно вибрано пункт.

<a name="uo-automenu-поведінка"></a>
### Поведінка

- Під час кожного оновлення клієнта hook шукає ще не закрите серверне меню, заголовок якого містить `prompt`. Якщо знайдено пункт, підпис якого містить `choice`, клієнт вибирає його. Hook залишається зареєстрованим після вибору, тому спрацює й на наступних відповідних меню. Видалити hooks можна через `UO.CancelMenu()`.

<a name="uo-automenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-automenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-очікувати-меню-із-заголовком-choose-material-та-вибирати-пункт-із-текстом-copper---прямий-скрипт"></a>
#### 1. Очікувати меню із заголовком "Choose material" та вибирати пункт із текстом "Copper". - Прямий скрипт

**Параметри та порядок виконання:**

- Очікувати меню із заголовком "Choose material" та вибирати пункт із текстом "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2-підрядки-порівнюються-без-урахування-регістру-hook-діє-і-наступні-збіглися-меню---функція-сценарію"></a>
#### 2. Підрядки порівнюються без урахування регістру; hook діє і наступні збіглися меню. - Функція сценарію

**Параметри та порядок виконання:**

- Підрядки порівнюються без урахування регістру; hook діє і наступні збіглися меню.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3-зареєструвати-hook-на-час-цієї-задачі-потім-видалити-всі-hooks-цього-клієнта---клас-сценарію"></a>
#### 3. Зареєструвати hook на час цієї задачі, потім видалити всі hooks цього клієнта. - Клас сценарію

**Параметри та порядок виконання:**

- Зареєструвати hook на час цієї задачі, потім видалити всі hooks цього клієнта.
- Інші дії скрипту можуть виконуватися до появи меню.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-automenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Параметри:** `prompt` (Any), `choice` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uocancelallmenuhooks)

<a name="uo-cancelallmenuhooks-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelAllMenuHooks();
```

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.

<a name="uo-cancelallmenuhooks-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-cancelallmenuhooks-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-cancelallmenuhooks-поведінка"></a>
### Поведінка

- Викликає ClearMenuHooks менеджера. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього служить CloseMenu.

<a name="uo-cancelallmenuhooks-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-cancelallmenuhooks-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1-зняти-всі-hooks---прямий-скрипт"></a>
#### 1. Зняти всі hooks - прямий скрипт

**Параметри та порядок виконання:**

- Видалення відноситься до всього набору menu hooks клієнта.

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2-обмежити-дію-automenu---функція-сценарію"></a>
#### 2. Обмежити дію AutoMenu - функція сценарію

**Параметри та порядок виконання:**

- Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3-зупинити-автоматичний-вибір-та-закрити-меню--клас-сценарію"></a>
#### 3. Зупинити автоматичний вибір та закрити меню – клас сценарію

**Параметри та порядок виконання:**

- Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelallmenuhooks-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uocancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uocancelmenu) · [English](EN-UO-Topic-menus-context-menus#uocancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uocancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uocancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uocancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uocancelmenu)

<a name="uo-cancelmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelMenu();
```

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.

<a name="uo-cancelmenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-cancelmenu-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-cancelmenu-поведінка"></a>
### Поведінка

- Викликає ClearMenuHooks менеджера. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього служить CloseMenu.

<a name="uo-cancelmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-cancelmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1-зняти-всі-hooks---прямий-скрипт"></a>
#### 1. Зняти всі hooks - прямий скрипт

**Параметри та порядок виконання:**

- Видалення відноситься до всього набору menu hooks клієнта.

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2-обмежити-дію-automenu---функція-сценарію"></a>
#### 2. Обмежити дію AutoMenu - функція сценарію

**Параметри та порядок виконання:**

- Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3-зупинити-автоматичний-вибір-та-закрити-меню--клас-сценарію"></a>
#### 3. Зупинити автоматичний вибір та закрити меню – клас сценарію

**Параметри та порядок виконання:**

- Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-cancelmenu-uocancelmenu--uocancelmenu"></a>
#### `UO.CancelMenu()` — `UO.CancelMenu()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uoclearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uoclearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclearcontextmenu)

<a name="uo-clearcontextmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearContextMenu();
```

Видаляє поточну локальну модель контекстного меню.

<a name="uo-clearcontextmenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clearcontextmenu-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-clearcontextmenu-поведінка"></a>
### Поведінка

- Викликає Dispose у ServerMenus.Context, якщо модель є; нове серверне меню може з'явитись після наступного запиту. Це не CloseMenu.

<a name="uo-clearcontextmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearcontextmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1-очистити-стан---прямий-скрипт"></a>
#### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє поточну локальну модель контекстного меню.

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2-очистити-після-налаштування--функція-сценарію"></a>
#### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Зняти локальне контекстне меню після прочитання знімка.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3-повторне-очищення--клас-сценарію"></a>
#### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearcontextmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeclearcontextmenu): `bridge.ClearContextMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uoclosemenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclosemenu) · [English](EN-UO-Topic-menus-context-menus#uoclosemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclosemenu) · [Français](FR-UO-Topic-menus-context-menus#uoclosemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclosemenu) · [Español](ES-UO-Topic-menus-context-menus#uoclosemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclosemenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclosemenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclosemenu)

<a name="uo-closemenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseMenu();
```

Скасує всі активні старі серверні меню через CancelForYoko.

<a name="uo-closemenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-closemenu-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-closemenu-поведінка"></a>
### Поведінка

- Перебирає знімок ServerMenus та скасовує кожну модель. Не видаляє автоматичні menu hooks та не закриває довільні gump/interface вікна.

<a name="uo-closemenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-closemenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1-скасувати-відкриті-меню--прямий-скрипт"></a>
#### 1. Скасувати відкриті меню – прямий скрипт

**Параметри та порядок виконання:**

- Скасування стосується старих MenuGump/серверних меню.

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2-видалити-hooks-та-скасувати-меню--функція-сценарію"></a>
#### 2. Видалити hooks та скасувати меню – функція сценарію

**Параметри та порядок виконання:**

- Набір автоматичного вибору та відкриті меню обробляються окремими командами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3-скасувати-після-перегляду--клас-сценарію"></a>
#### 3. Скасувати після перегляду – клас сценарію

**Параметри та порядок виконання:**

- Знімок списку зберігається в items навіть після скасування меню.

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
<a name="uo-closemenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryreply)

<a name="uo-consoleentryreply-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConsoleEntryReply(object? text);
```

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryreply-параметри"></a>
### Параметри

- `text` — Значення, яке перетворюється на рядок. Порожній рядок надсилається як порожня відповідь.

<a name="uo-consoleentryreply-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-consoleentryreply-поведінка"></a>
### Поведінка

- Обидві команди прямують до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

<a name="uo-consoleentryreply-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-consoleentryreply-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1-відповідь-на-prompt--прямий-скрипт"></a>
#### 1. Відповідь на prompt – прямий скрипт

**Параметри та порядок виконання:**

- Надсилання відноситься до поточного серверного запиту введення.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2-порожня-відповідь--функція-сценарію"></a>
#### 2. Порожня відповідь – функція сценарію

**Параметри та порядок виконання:**

- Порожній текст передається менеджеру як порожня відповідь.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3-відповідь-із-змінної--клас-сценарію"></a>
#### 3. Відповідь із змінної – клас сценарію

**Параметри та порядок виконання:**

- Ім'я змінної не впливає на вибраний формат prompt.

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
<a name="uo-consoleentryreply-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

<a name="uo-consoleentryunicodereply-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryunicodereply-параметри"></a>
### Параметри

- `text` — Значення, яке перетворюється на рядок. Порожній рядок надсилається як порожня відповідь.

<a name="uo-consoleentryunicodereply-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-consoleentryunicodereply-поведінка"></a>
### Поведінка

- Обидві команди прямують до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

<a name="uo-consoleentryunicodereply-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-consoleentryunicodereply-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1-відповідь-на-prompt--прямий-скрипт"></a>
#### 1. Відповідь на prompt – прямий скрипт

**Параметри та порядок виконання:**

- Надсилання відноситься до поточного серверного запиту введення.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2-порожня-відповідь--функція-сценарію"></a>
#### 2. Порожня відповідь – функція сценарію

**Параметри та порядок виконання:**

- Порожній текст передається менеджеру як порожня відповідь.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3-відповідь-із-змінної--клас-сценарію"></a>
#### 3. Відповідь із змінної – клас сценарію

**Параметри та порядок виконання:**

- Ім'я змінної не впливає на вибраний формат prompt.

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
<a name="uo-consoleentryunicodereply-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uogetcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uogetcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uogetcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uogetcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uogetcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uogetcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uogetcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uogetcontextmenu)

<a name="uo-getcontextmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetContextMenu();
```

Читає рядки пунктів поточної моделі контекстного меню.

<a name="uo-getcontextmenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getcontextmenu-повернене-значення"></a>
### Повернене значення

Array рядків з ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

<a name="uo-getcontextmenu-поведінка"></a>
### Поведінка

- Не надсилає RequestContextMenu і не чекає на серверну відповідь. Щоб отримати нове меню, спочатку окремо запитайте його та дочекайтеся появи моделі. ClearContextMenu видаляє модель після читання.

<a name="uo-getcontextmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getcontextmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1-прочитати-поточне-меню--прямий-скрипт"></a>
#### 1. Прочитати поточне меню – прямий скрипт

**Параметри та порядок виконання:**

- Читається вже існуюча модель.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2-запитати-та-прочитати-пізніше--функція-сценарію"></a>
#### 2. Запитати та прочитати пізніше — функція сценарію

**Параметри та порядок виконання:**

- 500 мс - пауза прикладу, не гарантія відповіді сервера; порожній масив допустимо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3-знімок-перед-очищенням--клас-сценарію"></a>
#### 3. Знімок перед очищенням – клас сценарію

**Параметри та порядок виконання:**

- Збережений масив не зникає після очищення моделі меню.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontextmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetcontextmenu): `bridge.GetContextMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uogetlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetlastmenuitems)

<a name="uo-getlastmenuitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLastMenuItems();
```

Читає пункти відкритого старого серверного меню.

<a name="uo-getlastmenuitems-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getlastmenuitems-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє потрібне меню дає порожній масив.

<a name="uo-getlastmenuitems-поведінка"></a>
### Поведінка

- Вибирається останнє меню знімка ServerMenus. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="uo-getlastmenuitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getlastmenuitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlastmenuitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuitems): `bridge.GetLastMenuItems()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uogetmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitems)

<a name="uo-getmenuitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMenuItems(object? caption);
```

Читає пункти відкритого старого серверного меню.

<a name="uo-getmenuitems-параметри"></a>
### Параметри

- `caption` — Підстроювання заголовка старого серверного меню; пошук OrdinalIgnoreCase. Порожній рядок відповідає будь-якому заголовку.

<a name="uo-getmenuitems-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє потрібне меню дає порожній масив.

<a name="uo-getmenuitems-поведінка"></a>
### Поведінка

- Вибирається останнє не-Disposed меню з підрядком заголовка. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="uo-getmenuitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getmenuitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**Параметри:** `caption` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uogetmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitemsex)

<a name="uo-getmenuitemsex-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

Читає пункти відкритого старого серверного меню.

<a name="uo-getmenuitemsex-параметри"></a>
### Параметри

- `caption` — Підстроювання заголовка старого серверного меню; пошук OrdinalIgnoreCase. Порожній рядок відповідає будь-якому заголовку.

<a name="uo-getmenuitemsex-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки graphicHex|hueHex|index|name, наприклад 0x0001|0x0000|1|choice. Відсутнє потрібне меню дає порожній масив.

<a name="uo-getmenuitemsex-поведінка"></a>
### Поведінка

- Вибирається останнє не-Disposed меню з підрядком заголовка. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="uo-getmenuitemsex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getmenuitemsex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitemsex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**Параметри:** `caption` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uomenuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uomenuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uomenuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uomenuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenuhookpresent)

<a name="uo-menuhookpresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MenuHookPresent();
```

Читає наявність зареєстрованих menu hooks.

<a name="uo-menuhookpresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-menuhookpresent-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - _manager. "HasMenuHooks", "0" - hooks немає. Саме меню може ще бути відсутнім.

<a name="uo-menuhookpresent-поведінка"></a>
### Поведінка

- Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-menuhookpresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-menuhookpresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає наявність зареєстрованих menu hooks.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menuhookpresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemenuhookpresent): `bridge.MenuHookPresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uomenupresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenupresent) · [English](EN-UO-Topic-menus-context-menus#uomenupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenupresent) · [Français](FR-UO-Topic-menus-context-menus#uomenupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenupresent) · [Español](ES-UO-Topic-menus-context-menus#uomenupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenupresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenupresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenupresent)

<a name="uo-menupresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MenuPresent();
```

MenuPresent прямо викликає WaitingMenu.

<a name="uo-menupresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-menupresent-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 - є server menu, '0' - ні.

<a name="uo-menupresent-поведінка"></a>
### Поведінка

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстні меню чи зареєстровані hooks.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-menupresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-menupresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- MenuPresent прямо викликає WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстні меню чи зареєстровані hooks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menupresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgemenupresent): `bridge.MenuPresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [English](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uorequestcontextmenu-1)

<a name="uo-requestcontextmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RequestContextMenu(object? objID);
```

Вимагає контекстне меню об'єкта.

<a name="uo-requestcontextmenu-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="uo-requestcontextmenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-requestcontextmenu-поведінка"></a>
### Поведінка

- Явний запит зі скрипта не потребує Shift і не залежить від GUI HoldShiftForContext. Відповідь читається окремо через GetContextMenu; рядок меню не вибирається. Звичайний клік у GUI зберігає свою перевірку Shift.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-requestcontextmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-requestcontextmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає контекстне меню об'єкта.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Явний запит зі скрипта не потребує Shift і не залежить від GUI HoldShiftForContext. Відповідь читається окремо через GetContextMenu; рядок меню не вибирається. Звичайний клік у GUI зберігає свою перевірку Shift.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-requestcontextmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgerequestcontextmenu): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uosetcontextmenuhook)

<a name="uo-setcontextmenuhook-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

Реєструє одноразовий вибір контекстного меню.

<a name="uo-setcontextmenuhook-параметри"></a>
### Параметри

- `menuID` - Serial об'єкта меню, наводиться до uint; 0 підходить будь-якому serial. Це не server gump ID.
- `entryNumber` - Нульовий індекс пункту; негативне значення вимикає очікуваний context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="uo-setcontextmenuhook-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-setcontextmenuhook-поведінка"></a>
### Поведінка

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.
- Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

<a name="uo-setcontextmenuhook-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setcontextmenuhook-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Реєструє одноразовий вибір контекстного меню.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcontextmenuhook-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**Параметри:** `menuID` (Any), `entryNumber` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesetcontextmenuhook): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uowaitmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uowaitmenu-1) · [English](EN-UO-Topic-menus-context-menus#uowaitmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uowaitmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uowaitmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uowaitmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uowaitmenu-1)

<a name="uo-waitmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

Реєструє три одноразові menu hooks.

<a name="uo-waitmenu-параметри"></a>
### Параметри

- `menuCaption / prompt1 / prompt2 / prompt3` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `menuCaption` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt1` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt2` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt3` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `elementCaption / choice1 / choice2 / choice3` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `elementCaption` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice1` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice2` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice3` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.

<a name="uo-waitmenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waitmenu-поведінка"></a>
### Поведінка

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.
- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.
- Для форм menu/choice менеджер вибирає перше меню, заголовок якого містить prompt без урахування регістру; SessionMenu вибирає перший пункт, ім'я якого містить choice так само без урахування регістру. Порожній текст підходить будь-кому; числовий текст - фрагмент імені, не індекс. Успішний вибір надсилає відповідь та закриває локальне меню. Одноразовий hook видаляється лише після успішного вибору, постійний залишається.

<a name="uo-waitmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Реєструє три одноразові menu hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**Параметри:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgewaitmenu): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**Параметри:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitmenu).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**Параметри:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowaitmenu).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**Параметри:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowaitmenu).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uowaittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uowaittextentry) · [English](EN-UO-Topic-menus-context-menus#uowaittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaittextentry) · [Français](FR-UO-Topic-menus-context-menus#uowaittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uowaittextentry) · [Español](ES-UO-Topic-menus-context-menus#uowaittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uowaittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uowaittextentry)

<a name="uo-waittextentry-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTextEntry(object? value);
```

Намагається записати текст у textentry поточного gump.

<a name="uo-waittextentry-параметри"></a>
### Параметри

- `value` — Текст через ToString; зберігається як переданий.

<a name="uo-waittextentry-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waittextentry-поведінка"></a>
### Поведінка

- ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.
- Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо відповідного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump з явним ID/індексом.

<a name="uo-waittextentry-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittextentry-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Намагається записати текст у textentry поточного gump.

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо відповідного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump з явним ID/індексом.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittextentry-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetgumpvalue): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uowaitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingformenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingformenu)

<a name="uo-waitingformenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
```

Обмежено чекає необхідну кількість появи server menu.

<a name="uo-waitingformenu-параметри"></a>
### Параметри

- `delay` — int timeout у мілісекундах, негативний стає 0. Навіть при 0 виконується одна перевірка.
- `delayValue` — int timeout у мілісекундах, негативний стає 0. Навіть при 0 виконується одна перевірка.
- `menuCount` — необов'язкова кількість появи, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `menuCountValue` — необов'язкова кількість появи, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `blockMenu` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `blockMenuValue` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `menuName` — необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `menuNameValue` — необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `skillOrSerial` — Необов'язковий останній аргумент: TriggerWaitAction може спочатку використовувати навичку на ім'я або об'єкт по serial. За замовчуванням 0 – без дії.

<a name="uo-waitingformenu-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 - помічені мінімум menuCount різних появ і останнє має потрібний заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

<a name="uo-waitingformenu-поведінка"></a>
### Поведінка

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity збільшує лічильник. Порожня identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.
- Кордон count перевіряється тільки за нової identity. При збігу та blockMenu закриває menu. Між перевірками UO.Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

<a name="uo-waitingformenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitingformenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Обмежено чекає необхідну кількість появи server menu.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity збільшує лічильник. Порожня identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Кордон count перевіряється тільки за нової identity. При збігу та blockMenu закриває menu. Між перевірками UO.Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingformenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitingformenu-uowaitingformenudelay--uowaitingformenuany"></a>
#### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**Параметри:** `delay` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount--uowaitingformenuanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**Параметри:** `delay` (Any), `menuCount` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu--uowaitingformenuanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**Параметри:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-4#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu-menuname--uowaitingformenuanyanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**Параметри:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu-1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelayvalue-menucountvalue-blockmenuvalue-menunamevalue-skillorserial--uowaitingformenuanyanyanyanyany"></a>
#### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**Параметри:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](Runtime-Helpers-4#injectionscriptruntimeinjectionapiuotriggerwaitaction): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuidentity): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetlastmenucaption): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

                if (identity.Length == 0)

                {

                    // Reset between server menus so an identical menu opened again

                    // still counts as a new appearance.

                    previousIdentity = string.Empty;

                }

                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))

                {

                    previousIdentity = identity;

                    observedMenuCount++;

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uowaitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingmenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingmenu)

<a name="uo-waitingmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.WaitingMenu();
```

Читає _world.ServerMenus.Snapshot().Length != 0.

<a name="uo-waitingmenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-waitingmenu-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - в "ServerMenus" є хоча б одне меню, "0" - ні. Це наявність меню, не очікування на скрипт.

<a name="uo-waitingmenu-поведінка"></a>
### Поведінка

- Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-waitingmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitingmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingmenu).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgewaitingmenu): `bridge.WaitingMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
