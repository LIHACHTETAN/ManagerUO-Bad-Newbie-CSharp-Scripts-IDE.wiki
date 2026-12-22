# Команды UO 32

<a name="entry-api-uo-waitmenu"></a>

[Українська](UO-Commands-31#entry-api-uo-waitmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitmenu) · [English](EN-UO-Commands-24#entry-api-uo-waitmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitmenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) · [日本語](JA-UO-Commands-28#entry-api-uo-waitmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitmenu)

<a name="entry-api-uo-waitmenu-uowaitmenu"></a>
## UO.WaitMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waitmenu-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

Каждая пара заголовок/пункт добавляет одно одноразовое правило; формы с 2/4/6 аргументами создают соответственно 1/2/3 правила.

<a name="entry-api-uo-waitmenu-параметры"></a>
### Параметры

- `menuCaption / prompt1 / prompt2 / prompt3` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `menuCaption` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt1` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt2` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt3` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `elementCaption / choice1 / choice2 / choice3` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `elementCaption` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice1` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice2` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice3` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.

<a name="entry-api-uo-waitmenu-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waitmenu-поведение"></a>
### Поведение

- Каждая пара передаётся _manager.AddMenuHook(prompt, choice, false). Зарегистрированные формы — 2/4/6 аргументов. false обозначает одноразовый hook; AutoMenu/двухаргументный VendorMenu используют постоянный hook.
- Не блокирует скрипт до появления меню. Hook расходуется менеджером при подходящем меню; результат выполнения сервером не возвращается. Для наличия меню используйте WaitingMenu, для hooks — MenuHookPresent.
- Выбираются первое открытое меню и первый пункт, текст которых содержит соответствующие подстроки без учёта регистра. Пустая строка подходит любому тексту; число как текст является подстрокой, а не индексом. Успешный выбор отправляет ответ и закрывает меню. Одноразовое правило расходуется после выбора, повторяемое может сработать снова; оба прекращают действие при завершении владельца или явной отмене.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-waitmenu-срок-действия-автоответов"></a>
### Срок действия автоответов

Созданное скриптом правило принадлежит его запуску и текущей именованной фоновой процедуре. Stop, обычное завершение или необработанное исключение владельца автоматически прекращают действие его правил.

`UO.WaitMenu` расходует каждое правило после успешного выбора. `UO.AutoMenu` и `UO.VendorMenu` с двумя аргументами могут отвечать повторно только пока владелец активен. «Постоянное» означает повторяемое в пределах этого времени жизни.

Остановка фоновой процедуры сохраняет правила основной процедуры, других скриптов и ручные настройки консоли. `UO.CancelMenu()` остаётся явной очисткой всех автоответов этого клиента; не добавляйте его в `finally` для очистки владельца.

`UO.MenuHookPresent()` удаляет истёкшие регистрации и возвращает `1`, если в клиенте есть хотя бы одно действующее правило любого владельца, иначе `0`.

В примерах с регистрацией `UO.Wait(10000)` сохраняет владельца активным во время ожидания 10 секунд. Этот вызов не открывает меню: в это время откройте нужный игровой объект. После завершения неиспользованное правило прекращает действие.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-waitmenu-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waitmenu-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
// Сохраняем владельца активным во время ожидания меню.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Каждая пара заголовок/пункт добавляет одно одноразовое правило; формы с 2/4/6 аргументами создают соответственно 1/2/3 правила.

```csharp
UO.WaitMenu("Craft", "Tools");
// Сохраняем владельца активным во время ожидания меню.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Каждая пара передаётся _manager.AddMenuHook(prompt, choice, false). Зарегистрированные формы — 2/4/6 аргументов. false обозначает одноразовый hook; AutoMenu/двухаргументный VendorMenu используют постоянный hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    // Сохраняем владельца активным во время ожидания меню.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-waitmenu-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не блокирует скрипт до появления меню. Hook расходуется менеджером при подходящем меню; результат выполнения сервером не возвращается. Для наличия меню используйте WaitingMenu, для hooks — MenuHookPresent.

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
        // Сохраняем владельца активным во время ожидания меню.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitmenu-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**Параметры:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](RU-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**Параметры:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](RU-Runtime-Helpers-1#helper-1dd638591e5553ef).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**Параметры:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](RU-Runtime-Helpers-2#helper-20cd9b71fe8a3996).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**Параметры:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](RU-Runtime-Helpers-5#helper-54212fbd911f8ed9).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittarget"></a>

[Українська](UO-Commands-31#entry-api-uo-waittarget) · [Русский](RU-UO-Commands-32#entry-api-uo-waittarget) · [English](EN-UO-Commands-24#entry-api-uo-waittarget) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittarget) · [Français](FR-UO-Commands-27#entry-api-uo-waittarget) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittarget) · [Español](ES-UO-Commands-26#entry-api-uo-waittarget) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) · [日本語](JA-UO-Commands-29#entry-api-uo-waittarget) · [한국어](KO-UO-Commands-27#entry-api-uo-waittarget)

<a name="entry-api-uo-waittarget-uowaittarget"></a>
## UO.WaitTarget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittarget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

<a name="entry-api-uo-waittarget-параметры"></a>
### Параметры

- `target` — Положительный разрешённый serial/алиас ставится напрямую, остальные параметры игнорируются. 0 или -1 включает поиск; другой числовой sentinel отменяет следующую цель.
- `type` — Необязательный graphic/type либо маска типов; -1 без ограничения. Именованные типы разрешает ResolveType/ParseTypeMask.
- `color` — Необязательный hue: -1 или 0xFFFF без ограничения.
- `distance` — Необязательный максимум расстояния в клетках; по умолчанию GetFindDistance. Разбор ResolveCompactDistance допускает специальные значения согласно настройке поиска.
- `notoriety` — Необязательный номер/маска notoriety. Непустая маска ограничивает кандидатов Mobile; без неё рассматриваются mobiles и world items.
- `nearest` — Необязательный bool, по умолчанию true: сортирует по расстоянию, затем serial.
- `maxZ` — Необязательный максимум abs(Z-selfZ), по умолчанию GetFindVertical.

<a name="entry-api-uo-waittarget-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waittarget-поведение"></a>
### Поведение

- При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.
- Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

<a name="entry-api-uo-waittarget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittarget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

```csharp
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="entry-api-uo-waittarget-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittarget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Параметры:** `target` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Параметры:** `target` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Параметры:** `target` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Параметры:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Параметры:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Параметры:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](RU-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetground"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetground) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetground) · [English](EN-UO-Commands-24#entry-api-uo-waittargetground) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetground) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetground) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetground) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetground) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetground)

<a name="entry-api-uo-waittargetground-uowaittargetground"></a>
## UO.WaitTargetGround

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetground-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

<a name="entry-api-uo-waittargetground-параметры"></a>
### Параметры

- `type` — Graphic/type int, hex-строка либо установленный именованный type. Это не serial предмета.
- `color` — Необязательный int hue; по умолчанию -1 — любой цвет.

<a name="entry-api-uo-waittargetground-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waittargetground-поведение"></a>
### Поведение

- Область: ground/container selector 1 без рекурсивного поиска. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.
- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

<a name="entry-api-uo-waittargetground-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetground-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Область: ground/container selector 1 без рекурсивного поиска. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetground-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetground-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Параметры:** `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](RU-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](RU-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Параметры:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](RU-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](RU-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetlast"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetlast) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetlast) · [English](EN-UO-Commands-24#entry-api-uo-waittargetlast) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetlast) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetlast) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetlast) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetlast) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetlast) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetlast)

<a name="entry-api-uo-waittargetlast-uowaittargetlast"></a>
## UO.WaitTargetLast

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetlast-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetLast();
```

Готовит ответ на следующий серверный прицел через алиас lasttarget.

<a name="entry-api-uo-waittargetlast-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-waittargetlast-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-waittargetlast-поведение"></a>
### Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

<a name="entry-api-uo-waittargetlast-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetlast-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-1-подготовить-цель--прямой-скрипт"></a>
#### 1. Подготовить цель — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; используется lasttarget.
- Команда не открывает прицел и не выполняет действие сама.

```csharp
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-2-проверить-наличие-выбранного-объекта--функция-сценария"></a>
#### 2. Проверить наличие выбранного объекта — функция сценария

**Параметры и ход выполнения:**

- lasttarget должен разрешаться в загруженного персонажа для этого навыка.
- Проверка Exists отсеивает неизвестный объект; выбор типа объекта и допустимость навыка остаются условиями скрипта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetlast-3-отменить-подготовленную-цель--класс-сценария"></a>
#### 3. Отменить подготовленную цель — класс сценария

**Параметры и ход выполнения:**

- IsWaitTargetActive проверяет очередь ответов.
- CancelWaitTarget снимает подготовку, не закрывая уже открытый пользовательский прицел.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetlast-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](RU-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobject"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobject) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobject) · [English](EN-UO-Commands-24#entry-api-uo-waittargetobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobject) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobject) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobject) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetobject) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobject) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobject)

<a name="entry-api-uo-waittargetobject-uowaittargetobject"></a>
## UO.WaitTargetObject

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

Готовит один или два последовательных ответа serial на серверные прицелы.

<a name="entry-api-uo-waittargetobject-параметры"></a>
### Параметры

- `objID / id1 / id2` — Serial/ID предмета или персонажа, число либо hex/десятичная строка, self/backpack/lasttarget/lastobject или сохранённое имя AddObject. Это не type. Перед действием с именованным объектом проверяйте Exists; неразрешённый алиас даёт serial 0. Единственный аргумент задаёт одну цель. Числовая и строковая формы обновляют TicksTarget одинаково.
- `objID` — Serial/ID предмета или персонажа, число либо hex/десятичная строка, self/backpack/lasttarget/lastobject или сохранённое имя AddObject. Это не type. Перед действием с именованным объектом проверяйте Exists; неразрешённый алиас даёт serial 0. Единственный аргумент задаёт одну цель. Числовая и строковая формы обновляют TicksTarget одинаково.
- `id1` — Serial/ID предмета или персонажа, число либо hex/десятичная строка, self/backpack/lasttarget/lastobject или сохранённое имя AddObject. Это не type. Перед действием с именованным объектом проверяйте Exists; неразрешённый алиас даёт serial 0. Первая цель формы с двумя строками.
- `id2` — Serial/ID предмета или персонажа, число либо hex/десятичная строка, self/backpack/lasttarget/lastobject или сохранённое имя AddObject. Это не type. Перед действием с именованным объектом проверяйте Exists; неразрешённый алиас даёт serial 0. Вторая цель формы с двумя строками; применяется к следующему отдельному прицелу.

<a name="entry-api-uo-waittargetobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-waittargetobject-поведение"></a>
### Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

<a name="entry-api-uo-waittargetobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="entry-api-uo-waittargetobject-1-предварительно-выбрать-себя-для-навыка--прямой-скрипт"></a>
#### 1. Предварительно выбрать себя для навыка — прямой скрипт

**Параметры и ход выполнения:**

- id="self" — serial своего персонажа. CancelWaitTarget убирает ранее подготовленные ответы.
- UseSkill запрашивает навык; его серверный прицел получает подготовленную цель.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="entry-api-uo-waittargetobject-2-выбрать-известный-объект-по-числовому-serial--функция-сценария"></a>
#### 2. Выбрать известный объект по числовому serial — функция сценария

**Параметры и ход выполнения:**

- objectId — пример serial: замените своим. Это не graphic/type.
- Здесь цель только подготовлена. Следующий шаг скрипта должен вызвать действие, которое действительно ожидает target.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetobject-3-два-прицела-первый-объект-и-второй-объект--класс-сценария"></a>
#### 3. Два прицела: первый объект и второй объект — класс сценария

**Параметры и ход выполнения:**

- source и destination — предварительно заданные имена AddObject. GetSerial возвращает строки, подходящие для формы id1/id2.
- Первый серверный прицел использует first, второй — second. Подходит только действию с двумя последовательными прицелами; перед другим действием очищайте ненужную вторую цель.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**Параметры:** `objID` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**Параметры:** `objID` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**Параметры:** `id1` (String), `id2` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobjecttype"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobjecttype) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobjecttype) · [English](EN-UO-Commands-25#entry-api-uo-waittargetobjecttype) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobjecttype) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetobjecttype) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobjecttype) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobjecttype)

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttype"></a>
## UO.WaitTargetObjectType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetobjecttype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetObjectType(object? id, object? @type);
void UO.WaitTargetObjectType(object? id, object? @type, object? color);
```

Готовит две последовательные цели: заданный объект и найденный предмет на земле.

<a name="entry-api-uo-waittargetobjecttype-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `type` — Graphic/type второго предмета, int/hex/именованный type.
- `color` — Необязательный hue второго предмета; -1 по умолчанию любой.

<a name="entry-api-uo-waittargetobjecttype-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waittargetobjecttype-поведение"></a>
### Поведение

- Разрешает первый serial через GetObject; второй ищет FindType(type,color,1,-1,false). Если оба положительные, вызывает bridge.WaitTargetObject(first,second). Порядок целей сохраняется.
- Если хотя бы одна цель отсутствует/неположительная — сообщение и CancelNextTarget, обе цели не ставятся. Ветка не обновляет TicksTarget и не использует предмет.

<a name="entry-api-uo-waittargetobjecttype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetobjecttype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="entry-api-uo-waittargetobjecttype-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Готовит две последовательные цели: заданный объект и найденный предмет на земле.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="entry-api-uo-waittargetobjecttype-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Разрешает первый serial через GetObject; второй ищет FindType(type,color,1,-1,false). Если оба положительные, вызывает bridge.WaitTargetObject(first,second). Порядок целей сохраняется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetobjecttype-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Если хотя бы одна цель отсутствует/неположительная — сообщение и CancelNextTarget, обе цели не ставятся. Ветка не обновляет TicksTarget и не использует предмет.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobjecttype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttypeid-type--uowaittargetobjecttypeanyany"></a>
#### `UO.WaitTargetObjectType(id, type)` — `UO.WaitTargetObjectType(Any,Any)`

**Параметры:** `id` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](RU-Runtime-Helpers-4#helper-4765b1a464e17a90).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](RU-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttypeid-type-color--uowaittargetobjecttypeanyanyany"></a>
#### `UO.WaitTargetObjectType(id, type, color)` — `UO.WaitTargetObjectType(Any,Any,Any)`

**Параметры:** `id` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](RU-Runtime-Helpers-8#helper-8cc3fe90ea182ad3).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](RU-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)

        {

            int first = GetObject(id);

            int second = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (first <= 0 || second <= 0)

            {

                SystemMessage("UO.WaitTargetObjectType: object or ground item not found");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetObject(first, second);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetself"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetself) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetself) · [English](EN-UO-Commands-25#entry-api-uo-waittargetself) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetself) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetself) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetself) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetself) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetself) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetself) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetself)

<a name="entry-api-uo-waittargetself-uowaittargetself"></a>
## UO.WaitTargetSelf

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetself-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetSelf();
```

Готовит ответ на следующий серверный прицел через алиас self.

<a name="entry-api-uo-waittargetself-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-waittargetself-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-waittargetself-поведение"></a>
### Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

<a name="entry-api-uo-waittargetself-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetself-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="entry-api-uo-waittargetself-1-подготовить-цель--прямой-скрипт"></a>
#### 1. Подготовить цель — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; используется self.
- Команда не открывает прицел и не выполняет действие сама.

```csharp
UO.WaitTargetSelf();
```

<a name="entry-api-uo-waittargetself-2-проверить-наличие-выбранного-объекта--функция-сценария"></a>
#### 2. Проверить наличие выбранного объекта — функция сценария

**Параметры и ход выполнения:**

- self должен разрешаться в загруженного персонажа для этого навыка.
- Проверка Exists отсеивает неизвестный объект; выбор типа объекта и допустимость навыка остаются условиями скрипта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetself-3-отменить-подготовленную-цель--класс-сценария"></a>
#### 3. Отменить подготовленную цель — класс сценария

**Параметры и ход выполнения:**

- IsWaitTargetActive проверяет очередь ответов.
- CancelWaitTarget снимает подготовку, не закрывая уже открытый пользовательский прицел.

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
        UO.WaitTargetSelf();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetself-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetself-uowaittargetself--uowaittargetself"></a>
#### `UO.WaitTargetSelf()` — `UO.WaitTargetSelf()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](RU-Runtime-Helpers-D#helper-d4c5fc651b84da08).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargettile"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargettile) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargettile) · [English](EN-UO-Commands-25#entry-api-uo-waittargettile) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargettile) · [Français](FR-UO-Commands-27#entry-api-uo-waittargettile) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargettile) · [Español](ES-UO-Commands-26#entry-api-uo-waittargettile) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargettile) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargettile) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargettile)

<a name="entry-api-uo-waittargettile-uowaittargettile"></a>
## UO.WaitTargetTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargettile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetTile(object? selector);
void UO.WaitTargetTile(object? x, object? y, object? z);
void UO.WaitTargetTile(object? @type, object? x, object? y, object? z);
```

Готовит координатную цель с необязательной графикой тайла.

<a name="entry-api-uo-waittargettile-параметры"></a>
### Параметры

- `selector` — Только в форме с одним аргументом: строка "lasttile", повторяющая сохранённую точку.
- `type` — Graphic/type тайла, 0..65535, не serial. Ноль обозначает координатную цель без указанной графики. Присутствует в форме с четырьмя аргументами; в форме x/y/z равен 0.
- `x` — Мировая координата X на текущей карте, 0..65535. Это не пиксель экрана или координата гампа.
- `y` — Мировая координата Y на текущей карте, 0..65535.
- `z` — Высота игровой точки, для сетевого target используйте -128..127. Это не этаж и не слой экипировки.

<a name="entry-api-uo-waittargettile-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-waittargettile-поведение"></a>
### Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

<a name="entry-api-uo-waittargettile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargettile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="entry-api-uo-waittargettile-1-координаты-без-graphic--прямой-скрипт"></a>
#### 1. Координаты без graphic — прямой скрипт

**Параметры и ход выполнения:**

- x=1445, y=1690, z=0; отсутствующий type равен 0.
- Это точка мира. Команда не перемещает персонажа и не кладёт предмет в гамп.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="entry-api-uo-waittargettile-2-явно-указать-graphic-тайла--функция-сценария"></a>
#### 2. Явно указать graphic тайла — функция сценария

**Параметры и ход выполнения:**

- type=0x0CCA — пример графики; используйте реальный type выбранного тайла. x/y/z — его мировая позиция.
- Graphic и координаты должны описывать нужный объект карты; сервер проверяет допустимость цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-waittargettile-3-повторить-сохранённую-точку-последнего-target--класс-сценария"></a>
#### 3. Повторить сохранённую точку последнего target — класс сценария

**Параметры и ход выполнения:**

- selector допускает только строку lasttile без учёта регистра. Другая строка или число в одноаргументной форме вызывают ошибку.
- Используются последние поля тайла в TargetManager. До первого выбора они могут быть нулевыми: сначала выберите нужную точку в игре. Три или четыре аргумента позволяют задать её явно.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargettile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargettile-uowaittargettileselector--uowaittargettileany"></a>
#### `UO.WaitTargetTile(selector)` — `UO.WaitTargetTile(Any)`

**Параметры:** `selector` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-8#helper-8ab9f78c6f8a4f9f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](RU-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](RU-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](RU-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](RU-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue selector)

        {

            string name = selector.Kind == InjectionValueKind.String

                ? (selector.String ?? string.Empty).Trim()

                : string.Empty;

            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");



            int[] tile = bridge.LastTile() ?? Array.Empty<int>();

            if (tile.Length < 4)

            {

                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);

            ticksTarget = Timer();

        }
```

<a name="entry-api-uo-waittargettile-uowaittargettilex-y-z--uowaittargettileanyanyany"></a>
#### `UO.WaitTargetTile(x, y, z)` — `UO.WaitTargetTile(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-C#helper-cbbadbdf9fb639ac).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a name="entry-api-uo-waittargettile-uowaittargettiletype-x-y-z--uowaittargettileanyanyanyany"></a>
#### `UO.WaitTargetTile(type, x, y, z)` — `UO.WaitTargetTile(Any,Any,Any,Any)`

**Параметры:** `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-A#helper-a9bda87af54bd258).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](RU-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](RU-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargettype"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargettype) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargettype) · [English](EN-UO-Commands-25#entry-api-uo-waittargettype) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargettype) · [Français](FR-UO-Commands-27#entry-api-uo-waittargettype) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargettype) · [Español](ES-UO-Commands-26#entry-api-uo-waittargettype) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargettype) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargettype) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargettype)

<a name="entry-api-uo-waittargettype-uowaittargettype"></a>
## UO.WaitTargetType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargettype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetType(object? @type);
void UO.WaitTargetType(object? @type, object? color);
```

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

<a name="entry-api-uo-waittargettype-параметры"></a>
### Параметры

- `type` — Graphic/type int, hex-строка либо установленный именованный type. Это не serial предмета.
- `color` — Необязательный int hue; по умолчанию -1 — любой цвет.

<a name="entry-api-uo-waittargettype-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waittargettype-поведение"></a>
### Поведение

- Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.
- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

<a name="entry-api-uo-waittargettype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargettype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="entry-api-uo-waittargettype-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="entry-api-uo-waittargettype-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargettype-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargettype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargettype-uowaittargettypetype--uowaittargettypeany"></a>
#### `UO.WaitTargetType(type)` — `UO.WaitTargetType(Any)`

**Параметры:** `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](RU-Runtime-Helpers-0#helper-0ea55e88db2a87cd).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](RU-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a name="entry-api-uo-waittargettype-uowaittargettypetype-color--uowaittargettypeanyany"></a>
#### `UO.WaitTargetType(type, color)` — `UO.WaitTargetType(Any,Any)`

**Параметры:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](RU-Runtime-Helpers-B#helper-b15f43fecd5b6920).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](RU-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetxyz"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetxyz) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetxyz) · [English](EN-UO-Commands-25#entry-api-uo-waittargetxyz) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetxyz) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetxyz) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetxyz) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetxyz) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetxyz) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetxyz)

<a name="entry-api-uo-waittargetxyz-uowaittargetxyz"></a>
## UO.WaitTargetXYZ

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittargetxyz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTargetXYZ(object? x, object? y, object? z);
```

Готовит координатную цель с graphic=0 для следующего серверного прицела.

<a name="entry-api-uo-waittargetxyz-параметры"></a>
### Параметры

- `x` — Мировая координата X на текущей карте, 0..65535. Это не пиксель экрана или координата гампа.
- `y` — Мировая координата Y на текущей карте, 0..65535.
- `z` — Высота игровой точки, для сетевого target используйте -128..127. Это не этаж и не слой экипировки.

<a name="entry-api-uo-waittargetxyz-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

<a name="entry-api-uo-waittargetxyz-поведение"></a>
### Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

<a name="entry-api-uo-waittargetxyz-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittargetxyz-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-waittargetxyz-1-указать-точку-мира--прямой-скрипт"></a>
#### 1. Указать точку мира — прямой скрипт

**Параметры и ход выполнения:**

- X=1445, Y=1690, Z=0. Graphic равен 0.
- Ответ будет отправлен при появлении серверного координатного прицела.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-waittargetxyz-2-использовать-точку-под-персонажем--функция-сценария"></a>
#### 2. Использовать точку под персонажем — функция сценария

**Параметры и ход выполнения:**

- X/Y/Z считываются с собственного персонажа.
- Это координатная цель, а не object target на serial персонажа. Для последнего нужна WaitTargetSelf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

<a name="entry-api-uo-waittargetxyz-3-подготовить-точку-для-инструмента--класс-сценария"></a>
#### 3. Подготовить точку для инструмента — класс сценария

**Параметры и ход выполнения:**

- Координаты замените точкой добычи. UseType ищет лопату type=0x0F39 любого цвета в рюкзаке.
- Если подходящего инструмента нет, уберите подготовку через CancelWaitTarget, прежде чем переходить к другому действию.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetxyz-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittargetxyz-uowaittargetxyzx-y-z--uowaittargetxyzanyanyany"></a>
#### `UO.WaitTargetXYZ(x, y, z)` — `UO.WaitTargetXYZ(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-cef153fea5fceef5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittextentry"></a>

[Українська](UO-Commands-32#entry-api-uo-waittextentry) · [Русский](RU-UO-Commands-32#entry-api-uo-waittextentry) · [English](EN-UO-Commands-25#entry-api-uo-waittextentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittextentry) · [Français](FR-UO-Commands-27#entry-api-uo-waittextentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittextentry) · [Español](ES-UO-Commands-26#entry-api-uo-waittextentry) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittextentry) · [日本語](JA-UO-Commands-29#entry-api-uo-waittextentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waittextentry)

<a name="entry-api-uo-waittextentry-uowaittextentry"></a>
## UO.WaitTextEntry

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waittextentry-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.WaitTextEntry(object? value);
```

Пытается записать текст в textentry текущего gump.

<a name="entry-api-uo-waittextentry-параметры"></a>
### Параметры

- `value` — Текст через ToString; сохраняется как передан.

<a name="entry-api-uo-waittextentry-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-waittextentry-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.
- Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

<a name="entry-api-uo-waittextentry-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waittextentry-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="entry-api-uo-waittextentry-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Пытается записать текст в textentry текущего gump.

```csharp
UO.WaitTextEntry("Example");
```

<a name="entry-api-uo-waittextentry-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.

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

<a name="entry-api-uo-waittextentry-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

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
<a name="entry-api-uo-waittextentry-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**Параметры:** `value` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-b7165142cbef3cf4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waiting"></a>

[Українська](UO-Commands-32#entry-api-uo-waiting) · [Русский](RU-UO-Commands-32#entry-api-uo-waiting) · [English](EN-UO-Commands-25#entry-api-uo-waiting) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waiting) · [Français](FR-UO-Commands-27#entry-api-uo-waiting) · [Italiano](IT-UO-Commands-26#entry-api-uo-waiting) · [Español](ES-UO-Commands-26#entry-api-uo-waiting) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waiting) · [日本語](JA-UO-Commands-29#entry-api-uo-waiting) · [한국어](KO-UO-Commands-27#entry-api-uo-waiting)

<a name="entry-api-uo-waiting-uowaiting"></a>
## UO.Waiting

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waiting-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Waiting();
```

Проверяет, остались ли подготовленные ответы в очереди target.

<a name="entry-api-uo-waiting-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-waiting-возвращает"></a>
### Возвращает

int 1 — есть неотменённая отложенная цель объекта, тайла или отмена следующего прицела; 0 — очередь пуста. Это не наличие открытого курсора; для курсора используйте TargetPresent/Targeting.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-waiting-поведение"></a>
### Поведение

- Читается очередь всего клиента. Если одновременно работают несколько процедур, учитываются ответы каждой из них.
- Ноль означает только отсутствие ожидающего ответа. Он не подтверждает успешное применение навыка или заклинания на сервере.

<a name="entry-api-uo-waiting-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waiting-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Waiting();
UO.Print("Waiting: " + Convert.ToString(result));
```

<a name="entry-api-uo-waiting-1-проверить-подготовку--прямой-скрипт"></a>
#### 1. Проверить подготовку — прямой скрипт

**Параметры и ход выполнения:**

- После WaitTargetSelf и до серверного target ожидается 1.
- CancelWaitTarget убирает очередь; следующая проверка даст 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.Waiting()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-waiting-2-ограниченно-дождаться-расходования-ответа--функция-сценария"></a>
#### 2. Ограниченно дождаться расходования ответа — функция сценария

**Параметры и ход выполнения:**

- Параметров у проверки нет. UO.Wait=50 мс, максимум 20 ожиданий.
- При оставшемся ответе он отменяется. Проверку результата серверного действия добавляйте отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Waiting()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.Waiting()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waiting-3-показать-разницу-между-очередью-и-прицелом--класс-сценария"></a>
#### 3. Показать разницу между очередью и прицелом — класс сценария

**Параметры и ход выполнения:**

- Первая строка показывает отложенные ответы, вторая — состояние прицела.
- Возможна очередь без курсора и курсор без очереди; эти значения не взаимозаменяемы.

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
        UO.Print("Queued: " + Convert.ToString(UO.Waiting()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waiting-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waiting-uowaiting--uowaiting"></a>
#### `UO.Waiting()` — `UO.Waiting()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](RU-Runtime-Helpers-E#helper-e1bada92fcb5c152).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](RU-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitingmenu"></a>

[Українська](UO-Commands-32#entry-api-uo-waitingmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitingmenu) · [English](EN-UO-Commands-25#entry-api-uo-waitingmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitingmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitingmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitingmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitingmenu) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waitingmenu) · [日本語](JA-UO-Commands-29#entry-api-uo-waitingmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitingmenu)

<a name="entry-api-uo-waitingmenu-uowaitingmenu"></a>
## UO.WaitingMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-waitingmenu-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.WaitingMenu();
```

Читает _world.ServerMenus.Snapshot().Length != 0.

<a name="entry-api-uo-waitingmenu-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-waitingmenu-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не ожидание скрипта.

<a name="entry-api-uo-waitingmenu-поведение"></a>
### Поведение

- Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="entry-api-uo-waitingmenu-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-waitingmenu-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="entry-api-uo-waitingmenu-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="entry-api-uo-waitingmenu-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.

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

<a name="entry-api-uo-waitingmenu-3-полная-вспомогательная-функция--класс-сценария"></a>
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
<a name="entry-api-uo-waitingmenu-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](RU-Runtime-Helpers-6#helper-65f2988ae4ec998c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](RU-Runtime-Helpers-A#helper-aaf35b54c1fdea1d): `bridge.WaitingMenu()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-warmode"></a>

[Українська](UO-Commands-32#entry-api-uo-warmode) · [Русский](RU-UO-Commands-32#entry-api-uo-warmode) · [English](EN-UO-Commands-25#entry-api-uo-warmode) · [Deutsch](DE-UO-Commands-26#entry-api-uo-warmode) · [Français](FR-UO-Commands-27#entry-api-uo-warmode) · [Italiano](IT-UO-Commands-26#entry-api-uo-warmode) · [Español](ES-UO-Commands-26#entry-api-uo-warmode) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-warmode) · [日本語](JA-UO-Commands-29#entry-api-uo-warmode) · [한국어](KO-UO-Commands-27#entry-api-uo-warmode)

<a name="entry-api-uo-warmode-uowarmode"></a>
## UO.WarMode

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-warmode-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.WarMode();
void UO.WarMode(object? mode);
```

Читает или запрашивает боевой режим персонажа.

<a name="entry-api-uo-warmode-параметры"></a>
### Параметры

- `mode` — Необязательный int: 0 выключает, любое ненулевое значение включает. Форма без аргументов только читает.

<a name="entry-api-uo-warmode-возвращает"></a>
### Возвращает

Без аргументов Числовой флаг int: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет Player. С mode — null, результата нет.

<a name="entry-api-uo-warmode-поведение"></a>
### Поведение

- WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.
- Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.

<a name="entry-api-uo-warmode-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-warmode-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.WarMode();
UO.Print("WarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-warmode-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает или запрашивает боевой режим персонажа.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

<a name="entry-api-uo-warmode-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

<a name="entry-api-uo-warmode-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-warmode-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-warmode-uowarmode--uowarmode"></a>
#### `UO.WarMode()` — `UO.WarMode()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](RU-Runtime-Helpers-2#helper-2663962ee080d5f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](RU-Runtime-Helpers-0#helper-082bc053fa3c8409): `bridge.WarMode()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a name="entry-api-uo-warmode-uowarmodemode--uowarmodeinteger"></a>
#### `UO.WarMode(mode)` — `UO.WarMode(Integer)`

**Параметры:** `mode` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](RU-Runtime-Helpers-5#helper-5d3d2d95f9f743bd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](RU-Runtime-Helpers-E#helper-e56382f78bba2379): `bridge.WarMode(mode)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-wearitem"></a>

[Українська](UO-Commands-32#entry-api-uo-wearitem) · [Русский](RU-UO-Commands-32#entry-api-uo-wearitem) · [English](EN-UO-Commands-25#entry-api-uo-wearitem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-wearitem) · [Français](FR-UO-Commands-27#entry-api-uo-wearitem) · [Italiano](IT-UO-Commands-26#entry-api-uo-wearitem) · [Español](ES-UO-Commands-26#entry-api-uo-wearitem) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-wearitem) · [日本語](JA-UO-Commands-29#entry-api-uo-wearitem) · [한국어](KO-UO-Commands-27#entry-api-uo-wearitem)

<a name="entry-api-uo-wearitem-uowearitem"></a>
## UO.WearItem

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-wearitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.WearItem(object? layer, object? objID);
```

Надевает выбранный предмет на числовой слой своего персонажа.

<a name="entry-api-uo-wearitem-параметры"></a>
### Параметры

- `layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `objID` — ID конкретной загруженной вещи: целое число, hex-строка, "lasttarget" или имя AddObject. Это не type. Пример с 0x0F5E сначала ищет меч этого graphic и получает его ID.

<a name="entry-api-uo-wearitem-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-wearitem-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- [UO.EquipItems](RU-UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](RU-UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](RU-UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](RU-UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-wearitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-wearitem-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + Convert.ToString(UO.WearItem(1, item)));
```

<a name="entry-api-uo-wearitem-1-wearitem--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. WearItem — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-wearitem-2-wearitem--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. WearItem — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-wearitem-3-wearitem--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. WearItem — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-wearitem-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-wearitem-uowearitemlayer-objid--uowearitemanyany"></a>
#### `UO.WearItem(layer, objID)` — `UO.WearItem(Any,Any)`

**Параметры:** `layer` (Any), `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a3af1f402d37b20e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "wearitem": return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-weight"></a>

[Українська](UO-Commands-32#entry-api-uo-weight) · [Русский](RU-UO-Commands-32#entry-api-uo-weight) · [English](EN-UO-Commands-25#entry-api-uo-weight) · [Deutsch](DE-UO-Commands-26#entry-api-uo-weight) · [Français](FR-UO-Commands-27#entry-api-uo-weight) · [Italiano](IT-UO-Commands-26#entry-api-uo-weight) · [Español](ES-UO-Commands-26#entry-api-uo-weight) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-weight) · [日本語](JA-UO-Commands-29#entry-api-uo-weight) · [한국어](KO-UO-Commands-27#entry-api-uo-weight)

<a name="entry-api-uo-weight-uoweight"></a>
## UO.Weight

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-weight-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Weight();
```

Читает счётчик статуса своего персонажа: текущий вес в stones.

<a name="entry-api-uo-weight-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-weight-возвращает"></a>
### Возвращает

int — текущий вес в stones, 0..65535 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="entry-api-uo-weight-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Weight, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Weight читает общий вес, сообщённый сервером, в stones. Какие веса тела, экипировки и вложенных сумок входят в сумму, определяют правила шарда. Команда не обходит контейнеры, не суммирует веса предметов и не обновляет закрытые сумки. Это не свойство Weight отдельного предмета и не число items.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="entry-api-uo-weight-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-weight-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Weight();
UO.Print("Weight: " + Convert.ToString(result));
```

<a name="entry-api-uo-weight-1-вывести-сохранённый-счётчик--прямой-скрипт"></a>
#### 1. Вывести сохранённый счётчик — прямой скрипт

**Параметры и ход выполнения:**

- value хранит один вызов без аргументов для собственного персонажа; Convert.ToString форматирует число для журнала, не меняя его смысл.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-weight-2-наблюдать-изменение--функция-сценария"></a>
#### 2. Наблюдать изменение — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(500) разделяет before и after на 500 миллисекунд. difference может быть положительной, нулевой или отрицательной; промежуточные обновления и смена персонажа могут быть пропущены. Пауза относится к примеру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-weight-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- CanCarry(extra) получает дополнительный вес в stones; 10 — пример, не число стопок. Отвергает отрицательный extra, отсутствие Player или maximum <= 0, читает текущий вес и предел, затем возвращает bool: true либо false по extra <= maximum - current. Вычитание избегает переполнения current + extra. При перегрузе результат false даже для extra=0. Это локальная оценка, не разрешение сервера; чтения не атомарны, а нулевой вес может быть неизвестным.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-weight-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-weight-uoweight--uoweight"></a>
#### `UO.Weight()` — `UO.Weight()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#helper-6e37075a9fed271e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](RU-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-worldnum"></a>

[Українська](UO-Commands-32#entry-api-uo-worldnum) · [Русский](RU-UO-Commands-32#entry-api-uo-worldnum) · [English](EN-UO-Commands-25#entry-api-uo-worldnum) · [Deutsch](DE-UO-Commands-26#entry-api-uo-worldnum) · [Français](FR-UO-Commands-27#entry-api-uo-worldnum) · [Italiano](IT-UO-Commands-26#entry-api-uo-worldnum) · [Español](ES-UO-Commands-26#entry-api-uo-worldnum) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-worldnum) · [日本語](JA-UO-Commands-29#entry-api-uo-worldnum) · [한국어](KO-UO-Commands-27#entry-api-uo-worldnum)

<a name="entry-api-uo-worldnum-uoworldnum"></a>
## UO.WorldNum

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-worldnum-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.WorldNum();
```

Читает номер текущей карты из модели клиента.

<a name="entry-api-uo-worldnum-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-worldnum-возвращает"></a>
### Возвращает

int — индекс текущей карты клиента, обычно 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Пользовательский сервер может использовать иной набор карт. 0 — полноценная карта, не признак ошибки.

<a name="entry-api-uo-worldnum-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-worldnum-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-worldnum-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-worldnum-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Номер текущей карты сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="entry-api-uo-worldnum-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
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

<a name="entry-api-uo-worldnum-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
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
<a name="entry-api-uo-worldnum-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-worldnum-uoworldnum--uoworldnum"></a>
#### `UO.WorldNum()` — `UO.WorldNum()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9e8aa075762c2ad0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-x"></a>

[Українська](UO-Commands-32#entry-api-uo-x) · [Русский](RU-UO-Commands-32#entry-api-uo-x) · [English](EN-UO-Commands-25#entry-api-uo-x) · [Deutsch](DE-UO-Commands-27#entry-api-uo-x) · [Français](FR-UO-Commands-27#entry-api-uo-x) · [Italiano](IT-UO-Commands-26#entry-api-uo-x) · [Español](ES-UO-Commands-26#entry-api-uo-x) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-x) · [日本語](JA-UO-Commands-29#entry-api-uo-x) · [한국어](KO-UO-Commands-27#entry-api-uo-x)

<a name="entry-api-uo-x-uox"></a>
## UO.X

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-x-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.X();
```

Читает координату X из модели клиента.

<a name="entry-api-uo-x-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-x-возвращает"></a>
### Возвращает

int — координата X загруженного объекта. У персонажа/предмета мира это мировая клетка, у предмета в сумке — координата внутри контейнера. Неизвестный объект даёт 0, но X=0 также допустим.

<a name="entry-api-uo-x-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-x-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-x-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="entry-api-uo-x-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Координату x сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="entry-api-uo-x-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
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

<a name="entry-api-uo-x-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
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
<a name="entry-api-uo-x-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-x-uox--uox"></a>
#### `UO.X()` — `UO.X()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`](RU-Runtime-Helpers-2#helper-2bb7984554dd8617).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-y"></a>

[Українська](UO-Commands-32#entry-api-uo-y) · [Русский](RU-UO-Commands-32#entry-api-uo-y) · [English](EN-UO-Commands-25#entry-api-uo-y) · [Deutsch](DE-UO-Commands-27#entry-api-uo-y) · [Français](FR-UO-Commands-27#entry-api-uo-y) · [Italiano](IT-UO-Commands-26#entry-api-uo-y) · [Español](ES-UO-Commands-26#entry-api-uo-y) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-y) · [日本語](JA-UO-Commands-29#entry-api-uo-y) · [한국어](KO-UO-Commands-27#entry-api-uo-y)

<a name="entry-api-uo-y-uoy"></a>
## UO.Y

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-y-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Y();
```

Читает координату Y из модели клиента.

<a name="entry-api-uo-y-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-y-возвращает"></a>
### Возвращает

int — координата Y загруженного объекта. У персонажа/предмета мира это мировая клетка, у предмета в сумке — позиция внутри контейнера. Неизвестный объект даёт 0.

<a name="entry-api-uo-y-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-y-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-y-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="entry-api-uo-y-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Координату y сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="entry-api-uo-y-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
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

<a name="entry-api-uo-y-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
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
<a name="entry-api-uo-y-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-y-uoy--uoy"></a>
#### `UO.Y()` — `UO.Y()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`](RU-Runtime-Helpers-2#helper-257d48171c4454ff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-z"></a>

[Українська](UO-Commands-32#entry-api-uo-z) · [Русский](RU-UO-Commands-32#entry-api-uo-z) · [English](EN-UO-Commands-25#entry-api-uo-z) · [Deutsch](DE-UO-Commands-27#entry-api-uo-z) · [Français](FR-UO-Commands-27#entry-api-uo-z) · [Italiano](IT-UO-Commands-26#entry-api-uo-z) · [Español](ES-UO-Commands-26#entry-api-uo-z) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-z) · [日本語](JA-UO-Commands-29#entry-api-uo-z) · [한국어](KO-UO-Commands-27#entry-api-uo-z)

<a name="entry-api-uo-z-uoz"></a>
## UO.Z

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-z-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Z();
```

Читает высоту Z из модели клиента.

<a name="entry-api-uo-z-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-z-возвращает"></a>
### Возвращает

int — высота объекта в единицах мира, обычно -128..127. Это не номер этажа и не слой экипировки. 0 может быть реальной высотой или результатом отсутствия объекта.

<a name="entry-api-uo-z-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-z-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-z-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="entry-api-uo-z-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Высоту z сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="entry-api-uo-z-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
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

<a name="entry-api-uo-z-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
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
<a name="entry-api-uo-z-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-z-uoz--uoz"></a>
#### `UO.Z()` — `UO.Z()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`](RU-Runtime-Helpers-4#helper-459ab911d199795e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-movebetweentwocorners"></a>

<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-c-сигнатуры"></a>
<a name="entry-api-uo-movebetweentwocorners-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

Разрешение диагонали при двух заблокированных боковых клетках.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-параметры"></a>
<a name="entry-api-uo-movebetweentwocorners-параметры"></a>
### Параметры

- `value` — Необязательное новое значение. 0 запрещает, ненулевое становится 1. Сервер может отвергнуть такой проход независимо от клиентской настройки.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-возвращает"></a>
<a name="entry-api-uo-movebetweentwocorners-возвращает"></a>
### Возвращает

int — текущее сохранённое значение. Без аргумента только читает; с аргументом возвращает значение после применения правил выше. Это настройка, не результат движения.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-поведение"></a>
<a name="entry-api-uo-movebetweentwocorners-поведение"></a>
### Поведение

- Настройка хранится в состоянии runtime и используется соответствующими командами при запуске; изменение не переписывает уже построенный путь автоматически.
- Возврат исходного значения показан для обычного завершения. После аварийной остановки следующие строки восстановления не выполняются.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-movebetweentwocorners-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-простой-пример"></a>
<a name="entry-api-uo-movebetweentwocorners-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-1-прочитать-настройку--прямой-скрипт"></a>
<a name="entry-api-uo-movebetweentwocorners-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет, состояние не меняется.
- value — числовое значение этой настройки.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-2-установить-явное-значение--функция-сценария"></a>
<a name="entry-api-uo-movebetweentwocorners-2-установить-явное-значение--функция-сценария"></a>
#### 2. Установить явное значение — функция сценария

**Параметры и ход выполнения:**

- value=0. 0 запрещает, ненулевое становится 1. Сервер может отвергнуть такой проход независимо от клиентской настройки.
- applied показывает сохранённое значение, а не успешное достижение цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-реализация-команды"></a>
<a name="entry-api-uo-movebetweentwocorners-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-movebetweentwocorners-uo-movecheckstamina"></a>


<a name="entry-api-uo-movecheckstamina"></a>

<a name="entry-api-uo-movecheckstamina-uo-movecheckstamina"></a>
<a name="entry-api-uo-movecheckstamina-uomovecheckstamina"></a>
## UO.moveCheckStamina

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-movecheckstamina)

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="entry-api-uo-movecheckstamina-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

<a name="entry-api-uo-movecheckstamina-назначение"></a>
### Назначение

минимальная выносливость движения этого выполнения.

<a name="entry-api-uo-movecheckstamina-параметры"></a>
### Параметры

`value` — минимальная выносливость движения этого выполнения. `0…int.MaxValue`.

<a name="entry-api-uo-movecheckstamina-возвращаемое-значение"></a>
### Возвращаемое значение

`dynamic` → CLR `int`: `UO.moveCheckStamina()` / `UO.moveCheckStamina(value)`.

Начальное значение: `0`.

<a name="entry-api-uo-movecheckstamina-область-действия"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-movecheckstamina-реальное-поведение"></a>
### Реальное поведение

`InjectionRuntimeState.MoveCheckStamina → Pathfinder / PlayerMobile.Walk`.

Для данного выполнения true задаёт `moveCheckStamina=0`, false — 1. Проход через персонажей задаётся отдельным порогом `moveThroughNPC`; его явное значение не подменяется GUI IgnoreStamina. Сервер может отклонить движение.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="entry-api-uo-movecheckstamina-самостоятельные-примеры"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int threshold = Convert.ToInt32(UO.moveCheckStamina());
UO.Print("Local minimum stamina: " + threshold);
```

```csharp
UO.moveCheckStamina(25);
UO.Print("Explicit minimum: " + UO.moveCheckStamina());
UO.IgnoreStaminaCheck(true);
UO.Print("Ignore maps to zero: " + UO.moveCheckStamina());
```

<a name="entry-api-uo-movecheckstamina-через-чат"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,moveCheckStamina 0
```


<a name="entry-api-uo-moveheuristicmult"></a>

<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-c-сигнатуры"></a>
<a name="entry-api-uo-moveheuristicmult-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

Множитель эвристики Pathfinder в процентах.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-параметры"></a>
<a name="entry-api-uo-moveheuristicmult-параметры"></a>
### Параметры

- `value` — Необязательное новое значение. Целое >=0 сохраняется; перед поиском минимум 1. Значение 100 соответствует обычной оценке; >100 может предпочесть более быстрый поиск без гарантии минимальной стоимости. При Optimized=false используется 1.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-возвращает"></a>
<a name="entry-api-uo-moveheuristicmult-возвращает"></a>
### Возвращает

int — текущее сохранённое значение. Без аргумента только читает; с аргументом возвращает значение после применения правил выше. Это настройка, не результат движения.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-поведение"></a>
<a name="entry-api-uo-moveheuristicmult-поведение"></a>
### Поведение

- Настройка хранится в состоянии runtime и используется соответствующими командами при запуске; изменение не переписывает уже построенный путь автоматически.
- Возврат исходного значения показан для обычного завершения. После аварийной остановки следующие строки восстановления не выполняются.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-moveheuristicmult-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-простой-пример"></a>
<a name="entry-api-uo-moveheuristicmult-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-1-прочитать-настройку--прямой-скрипт"></a>
<a name="entry-api-uo-moveheuristicmult-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет, состояние не меняется.
- value — числовое значение этой настройки.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-2-установить-явное-значение--функция-сценария"></a>
<a name="entry-api-uo-moveheuristicmult-2-установить-явное-значение--функция-сценария"></a>
#### 2. Установить явное значение — функция сценария

**Параметры и ход выполнения:**

- value=100. Целое >=0 сохраняется; перед поиском минимум 1. Значение 100 соответствует обычной оценке; >100 может предпочесть более быстрый поиск без гарантии минимальной стоимости. При Optimized=false используется 1.
- applied показывает сохранённое значение, а не успешное достижение цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-реализация-команды"></a>
<a name="entry-api-uo-moveheuristicmult-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveheuristicmult-uo-moveopendoor"></a>


<a name="entry-api-uo-moveopendoor"></a>

<a name="entry-api-uo-moveopendoor-uomoveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-c-сигнатуры"></a>
<a name="entry-api-uo-moveopendoor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

Попытки открыть двери по ходу движения.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-параметры"></a>
<a name="entry-api-uo-moveopendoor-параметры"></a>
### Параметры

- `value` — Необязательное новое значение. 0 выключает, ненулевое становится 1. Явный openDoors в MoveXYZ заменяет этот флаг на время вызова.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-возвращает"></a>
<a name="entry-api-uo-moveopendoor-возвращает"></a>
### Возвращает

int — текущее сохранённое значение. Без аргумента только читает; с аргументом возвращает значение после применения правил выше. Это настройка, не результат движения.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-поведение"></a>
<a name="entry-api-uo-moveopendoor-поведение"></a>
### Поведение

- Настройка хранится в состоянии runtime и используется соответствующими командами при запуске; изменение не переписывает уже построенный путь автоматически.
- Возврат исходного значения показан для обычного завершения. После аварийной остановки следующие строки восстановления не выполняются.
- По умолчанию 0. При 1 клетки дверей считаются проходимыми во время A*; попытка открыть конкретную соседнюю дверь выполняется перед шагом. При отсутствии известного объекта двери используется запрос OpenDoor.
- Этот флаг сам не закрывает двери. Автоматическое закрывание при движении этого выполнения включает `UO.AutoCloseDoors(true)`; задержку задаёт `UO.AutoCloseDoorDelayMs(...)`. Эти настройки скрипта независимы от GUI. Запертая дверь или серверный запрет могут сорвать маршрут.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-moveopendoor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-простой-пример"></a>
<a name="entry-api-uo-moveopendoor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-1-прочитать-настройку--прямой-скрипт"></a>
<a name="entry-api-uo-moveopendoor-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет, состояние не меняется.
- value — числовое значение этой настройки.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-2-установить-явное-значение--функция-сценария"></a>
<a name="entry-api-uo-moveopendoor-2-установить-явное-значение--функция-сценария"></a>
#### 2. Установить явное значение — функция сценария

**Параметры и ход выполнения:**

- value=1. 0 выключает, ненулевое становится 1. Явный openDoors в MoveXYZ заменяет этот флаг на время вызова.
- applied показывает сохранённое значение, а не успешное достижение цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-autoclose-example"></a>
<a name="entry-api-uo-moveopendoor-пример-открывание-и-автоматическое-закрывание"></a>
### Пример: открывание и автоматическое закрывание


<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveopendoor-uo-moveopendoor-реализация-команды"></a>
<a name="entry-api-uo-moveopendoor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
<a name="entry-api-uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
<a name="entry-api-uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveopendoor-uo-movethroughcorner"></a>


