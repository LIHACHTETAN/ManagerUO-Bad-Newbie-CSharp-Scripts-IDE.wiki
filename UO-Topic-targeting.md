[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Вибір цілі (таргет)

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Відповідь на курсор вибору цілі та підготовка автоматичної відповіді командами WaitTarget. Підготовка цілі не запускає заклинання чи іншу дію: дію потрібно виконати окремо.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Вибір цілі | [UO.Target](UO-Topic-targeting#uo-target) |
| Ціль за ідентифікатором | [UO.TargetID](UO-Topic-targeting#uo-targetid) |
| Ціль-об’єкт | [UO.TargetToObject](UO-Topic-targeting#uo-targettoobject) |
| Ціль-клітина | [UO.TargetToTile](UO-Topic-targeting#uo-targettotile) |
| Ціль за координатами | [UO.TargetToXYZ](UO-Topic-targeting#uo-targettoxyz) |
| Ціль за видом ресурсу | [UO.TargetByResource](UO-Topic-targeting#uo-targetbyresource) |
| Підготовка відповіді на вибір цілі | [UO.WaitTarget](UO-Topic-targeting#uo-waittarget) |
| Підготовка цілі-об’єкта | [UO.WaitTargetObject](UO-Topic-targeting#uo-waittargetobject) |
| Підготовка цілі за типом | [UO.WaitTargetType](UO-Topic-targeting#uo-waittargettype) |
| Підготовка цілі-клітини | [UO.WaitTargetTile](UO-Topic-targeting#uo-waittargettile) |
| Підготовка цілі за координатами | [UO.WaitTargetXYZ](UO-Topic-targeting#uo-waittargetxyz) |
| Підготовка цілі «свій персонаж» | [UO.WaitTargetSelf](UO-Topic-targeting#uo-waittargetself) |
| Остання ціль | [UO.LastTarget](UO-Topic-targeting#uo-lasttarget) |
| Скасування вибору цілі | [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget) |
| Вибір цілі користувачем | [UO.ClientRequestObjectTarget](UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.WaitForClientTargetResponse](UO-Topic-targeting#uo-waitforclienttargetresponse) · [UO.ClientTargetResponse](UO-Topic-targeting#uo-clienttargetresponse) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Цілі

[UO.Target](UO-Topic-targeting#uo-target) · [UO.TargetID](UO-Topic-targeting#uo-targetid) · [UO.Targeting](UO-Topic-targeting#uo-targeting) · [UO.TargetPresent](UO-Topic-targeting#uo-targetpresent) · [UO.TargetToObject](UO-Topic-targeting#uo-targettoobject) · [UO.TargetToTile](UO-Topic-targeting#uo-targettotile) · [UO.TargetToXYZ](UO-Topic-targeting#uo-targettoxyz) · [UO.TargetByResource](UO-Topic-targeting#uo-targetbyresource) · [UO.LastTarget](UO-Topic-targeting#uo-lasttarget) · [UO.LastTargetX](UO-Topic-targeting#uo-lasttargetx) · [UO.LastTargetY](UO-Topic-targeting#uo-lasttargety) · [UO.LastTile](UO-Topic-targeting#uo-lasttile) · [UO.TicksTarget](UO-Topic-targeting#uo-tickstarget)

### Підготовка та скасування цілі

[UO.WaitTarget](UO-Topic-targeting#uo-waittarget) · [UO.WaitTargetObject](UO-Topic-targeting#uo-waittargetobject) · [UO.WaitTargetType](UO-Topic-targeting#uo-waittargettype) · [UO.WaitTargetObjectType](UO-Topic-targeting#uo-waittargetobjecttype) · [UO.WaitTargetTile](UO-Topic-targeting#uo-waittargettile) · [UO.WaitTargetXYZ](UO-Topic-targeting#uo-waittargetxyz) · [UO.WaitTargetSelf](UO-Topic-targeting#uo-waittargetself) · [UO.WaitTargetGround](UO-Topic-targeting#uo-waittargetground) · [UO.WaitTargetLast](UO-Topic-targeting#uo-waittargetlast) · [UO.WaitForTarget](UO-Topic-targeting#uo-waitfortarget) · [UO.IsWaitTargetActive](UO-Topic-targeting#uo-iswaittargetactive) · [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](UO-Topic-targeting#uo-cancelwaittarget)

### Вибір цілі користувачем

[UO.ClientRequestObjectTarget](UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.ClientTargetResponse](UO-Topic-targeting#uo-clienttargetresponse) · [UO.ClientTargetResponsePresent](UO-Topic-targeting#uo-clienttargetresponsepresent) · [UO.WaitForClientTargetResponse](UO-Topic-targeting#uo-waitforclienttargetresponse)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.WaitTargetObject

[Параметри, результат та всі сценарії](UO-Topic-targeting#uo-waittargetobject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Параметри, результат та всі сценарії](UO-Topic-targeting#uo-targettoxyz)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Повний опис команд

---

<a name="uo-canceltarget"></a>
## UO.CancelTarget

[Українська](UO-Topic-targeting#uo-canceltarget) · [Русский](RU-UO-Topic-targeting#uo-canceltarget) · [English](EN-UO-Topic-targeting#uo-canceltarget) · [Deutsch](DE-UO-Topic-targeting#uo-canceltarget) · [Français](FR-UO-Topic-targeting#uo-canceltarget) · [Italiano](IT-UO-Topic-targeting#uo-canceltarget) · [Español](ES-UO-Topic-targeting#uo-canceltarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-canceltarget) · [日本語](JA-UO-Topic-targeting#uo-canceltarget) · [한국어](KO-UO-Topic-targeting#uo-canceltarget)

<a name="uo-canceltarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelTarget();
```

Скасує активний курсор та очищає підготовлені відповіді на приціл.

<a name="uo-canceltarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-canceltarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-canceltarget-поведінка"></a>
### Поведінка

- Вже надіслані серверу відповіді не відгукуються.
- Локальний callback-приціл отримує скасування; для активного серверного прицілу відправляється скасування цілі.
- Черга загальна клієнта: її очищення належить до підготовленим відповідей всіх процедур.

<a name="uo-canceltarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-canceltarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

<a name="uo-canceltarget-1-зняти-підготовку--прямий-скрипт"></a>
#### 1. Зняти підготовку – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Відкладена відповідь на self видаляється.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

<a name="uo-canceltarget-2-замінити-раніше-підготовлену-точку--функція-сценарію"></a>
#### 2. Замінити раніше підготовлену точку – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690/0 — приклад нової точки світу.
- Старі відповіді забираються до постановки нової мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-canceltarget-3-відмовитись-після-тайм-ауту--клас-сценарію"></a>
#### 3. Відмовитись після тайм-ауту — клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=1000 мс - обмеження цього прикладу.
- Перевіряється черга, що залишилася, а не успішність навички. За відсутності серверного прицілу, наступна стороння команда не отримає стару відповідь.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-canceltarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-canceltarget-uocanceltarget--uocanceltarget"></a>
#### `UO.CancelTarget()` — `UO.CancelTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelwaittarget"></a>
## UO.CancelWaitTarget

[Українська](UO-Topic-targeting#uo-cancelwaittarget) · [Русский](RU-UO-Topic-targeting#uo-cancelwaittarget) · [English](EN-UO-Topic-targeting#uo-cancelwaittarget) · [Deutsch](DE-UO-Topic-targeting#uo-cancelwaittarget) · [Français](FR-UO-Topic-targeting#uo-cancelwaittarget) · [Italiano](IT-UO-Topic-targeting#uo-cancelwaittarget) · [Español](ES-UO-Topic-targeting#uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-cancelwaittarget) · [日本語](JA-UO-Topic-targeting#uo-cancelwaittarget) · [한국어](KO-UO-Topic-targeting#uo-cancelwaittarget)

<a name="uo-cancelwaittarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelWaitTarget();
```

Очищає підготовлені відповіді приціл.

<a name="uo-cancelwaittarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-cancelwaittarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-cancelwaittarget-поведінка"></a>
### Поведінка

- Вже надіслані серверу відповіді не відгукуються.
- Відкритий курсор залишається активним; пізніше його можна обробити вручну.
- Черга загальна клієнта: її очищення належить до підготовленим відповідей всіх процедур.

<a name="uo-cancelwaittarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-cancelwaittarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-1-зняти-підготовку--прямий-скрипт"></a>
#### 1. Зняти підготовку – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Відкладена відповідь на self видаляється.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-2-замінити-раніше-підготовлену-точку--функція-сценарію"></a>
#### 2. Замінити раніше підготовлену точку – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690/0 — приклад нової точки світу.
- Старі відповіді забираються до постановки нової мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-cancelwaittarget-3-відмовитись-після-тайм-ауту--клас-сценарію"></a>
#### 3. Відмовитись після тайм-ауту — клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=1000 мс - обмеження цього прикладу.
- Перевіряється черга, що залишилася, а не успішність навички. За відсутності серверного прицілу, наступна стороння команда не отримає стару відповідь.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelwaittarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Українська](UO-Topic-targeting#uo-clientrequestobjecttarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequestobjecttarget) · [English](EN-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Français](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Español](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequestobjecttarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequestobjecttarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)

<a name="uo-clientrequestobjecttarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClientRequestObjectTarget();
```

Відкриває локальний приціл для вибору предмета або персонажа.

<a name="uo-clientrequestobjecttarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clientrequestobjecttarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-clientrequestobjecttarget-поведінка"></a>
### Поведінка

- Попередній результат цього runtime скидається. Команда повертає одразу, не чекаючи кліка.
- Результат читається через ClientTargetResponse після WaitForClientTargetResponse або ClientTargetResponsePresent.
- Зупинка процедури, що виконується, знімає приціл, що належить їй, у найближчому кадрі. Якщо інший запит замінив курсор, його скасування не зачіпає.
- Один приціл інтерфейсу клієнта не можна одночасно використовувати для двох незалежних ручних виборів. Не запускайте новий запит, доки не обробили попередній запит.

<a name="uo-clientrequestobjecttarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clientrequestobjecttarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="uo-clientrequestobjecttarget-1-вибрати-предмет-чи-персонажа---прямий-скрипт"></a>
#### 1. Вибрати предмет чи персонажа - прямий скрипт

**Параметри та порядок виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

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

<a name="uo-clientrequestobjecttarget-2-скасування-є-відповіддю-але-не-обєктом--функція-сценарію"></a>
#### 2. Скасування є відповіддю, але не об'єктом – функція сценарію

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтеся до result[0] без перевірки довжини.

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

<a name="uo-clientrequestobjecttarget-3-вибрати-обєкт-і-зберегти-іменоване-посилання---клас-сценарію"></a>
#### 3. Вибрати об'єкт і зберегти іменоване посилання - клас сценарію

**Параметри та порядок виконання:**

- Відповідь містить п'ять полів; serial знаходиться в result[0]. Тайм-аут та скасування не дають придатного serial.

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
<a name="uo-clientrequestobjecttarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Українська](UO-Topic-targeting#uo-clientrequesttiletarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequesttiletarget) · [English](EN-UO-Topic-targeting#uo-clientrequesttiletarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [Français](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequesttiletarget) · [Español](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequesttiletarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequesttiletarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequesttiletarget)

<a name="uo-clientrequesttiletarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClientRequestTileTarget();
```

Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.

<a name="uo-clientrequesttiletarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clientrequesttiletarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-clientrequesttiletarget-поведінка"></a>
### Поведінка

- Попередній результат цього runtime скидається. Команда повертає одразу, не чекаючи кліка.
- Результат читається через ClientTargetResponse після WaitForClientTargetResponse або ClientTargetResponsePresent.
- Зупинка процедури, що виконується, знімає приціл, що належить їй, у найближчому кадрі. Якщо інший запит замінив курсор, його скасування не зачіпає.
- Один приціл інтерфейсу клієнта не можна одночасно використовувати для двох незалежних ручних виборів. Не запускайте новий запит, доки не обробили попередній запит.

<a name="uo-clientrequesttiletarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clientrequesttiletarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="uo-clientrequesttiletarget-1-прочитати-координати-обраного-тайлу--прямий-скрипт"></a>
#### 1. Прочитати координати обраного тайлу — прямий скрипт

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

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

<a name="uo-clientrequesttiletarget-2-зберегти-координати-обраної-клітини--функція-сценарію"></a>
#### 2. Зберегти координати обраної клітини – функція сценарію

**Параметри та порядок виконання:**

- Для клітини X/Y/Z знаходяться в полях 2/3/4. Global зберігає рядки; graphic і serial тут не заміняють координати.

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

<a name="uo-clientrequesttiletarget-3-перервати-локальний-вибір-клітини--клас-сценарію"></a>
#### 3. Перервати локальний вибір клітини – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний курсор. Наявність callback після скасування не означає успішного вибору.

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
<a name="uo-clientrequesttiletarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponse"></a>
## UO.ClientTargetResponse

[Українська](UO-Topic-targeting#uo-clienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponse) · [English](EN-UO-Topic-targeting#uo-clienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponse)

<a name="uo-clienttargetresponse-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ClientTargetResponse();
```

Копіює результат останнього локального ClientRequest* масив.

<a name="uo-clienttargetresponse-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clienttargetresponse-повернене-значення"></a>
### Повернене значення

Array з п'яти int: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або невідповідному виборі. Відсутні hue, map, індекс статичного шару та ознака land/static. Це не об'єкт із іменованими полями.

<a name="uo-clienttargetresponse-поведінка"></a>
### Поведінка

- Читання не споживає результату: його можна прочитати повторно. Новий ClientRequest* замінює його.
- Завжди перевіряйте ArrayLength(result)=5 перед зверненням за індексами.

<a name="uo-clienttargetresponse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clienttargetresponse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponse-1-вибрати-предмет-чи-персонажа---прямий-скрипт"></a>
#### 1. Вибрати предмет чи персонажа - прямий скрипт

**Параметри та порядок виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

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

<a name="uo-clienttargetresponse-2-прочитати-координати-вибраного-тайла--функція-сценарію"></a>
#### 2. Прочитати координати вибраного тайла – функція сценарію

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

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

<a name="uo-clienttargetresponse-3-скасування-є-відповіддю-але-не-обєктом--клас-сценарію"></a>
#### 3. Скасування є відповіддю, але не об'єктом – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтеся до result[0] без перевірки довжини.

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
<a name="uo-clienttargetresponse-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Українська](UO-Topic-targeting#uo-clienttargetresponsepresent) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponsepresent) · [English](EN-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponsepresent) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponsepresent) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponsepresent)

<a name="uo-clienttargetresponsepresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Перевіряє, чи отримано відповідь на останній локальний запит вибору.

<a name="uo-clienttargetresponsepresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clienttargetresponsepresent-повернене-значення"></a>
### Повернене значення

int 1 — callback вже відповів, включаючи скасування; 0 — новий вибір ще не завершено. Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає порожній Array.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-clienttargetresponsepresent-поведінка"></a>
### Поведінка

- Не означає наявність серверного прицілу й не описує чергу WaitTarget.
- Читання результату не скидає цей прапор; його скидає наступний ClientRequest*.

<a name="uo-clienttargetresponsepresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clienttargetresponsepresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponsepresent-1-скасування-є-відповіддю-але-не-обєктом--прямий-скрипт"></a>
#### 1. Скасування є відповіддю, але не об'єктом – прямий скрипт

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтеся до result[0] без перевірки довжини.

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

<a name="uo-clienttargetresponsepresent-2-перевірити-готовність-після-вибору-обєкта--функція-сценарію"></a>
#### 2. Перевірити готовність після вибору об'єкта – функція сценарію

**Параметри та порядок виконання:**

- Перевіряються і готовність відповіді, та її вміст. Ознака 1 не є serial об'єкта.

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

<a name="uo-clienttargetresponsepresent-3-опитування-готовності-вибору-клітини--клас-сценарію"></a>
#### 3. Опитування готовності вибору клітини – клас сценарію

**Параметри та порядок виконання:**

- Поллінг обмежений п'ятьма секундами. За відсутності відповіді курсор скасовується; поля X/Y/Z читаються лише з повної відповіді.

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
<a name="uo-clienttargetresponsepresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswaittargetactive"></a>
## UO.IsWaitTargetActive

[Українська](UO-Topic-targeting#uo-iswaittargetactive) · [Русский](RU-UO-Topic-targeting#uo-iswaittargetactive) · [English](EN-UO-Topic-targeting#uo-iswaittargetactive) · [Deutsch](DE-UO-Topic-targeting#uo-iswaittargetactive) · [Français](FR-UO-Topic-targeting#uo-iswaittargetactive) · [Italiano](IT-UO-Topic-targeting#uo-iswaittargetactive) · [Español](ES-UO-Topic-targeting#uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-iswaittargetactive) · [日本語](JA-UO-Topic-targeting#uo-iswaittargetactive) · [한국어](KO-UO-Topic-targeting#uo-iswaittargetactive)

<a name="uo-iswaittargetactive-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.IsWaitTargetActive();
```

Перевіряє, чи залишилися підготовлені відповіді у черзі target.

<a name="uo-iswaittargetactive-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-iswaittargetactive-повернене-значення"></a>
### Повернене значення

int 1 — є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0 - черга порожня. Не наявність відкритого курсора; для курсору використовуйте TargetPresent/Targeting.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-iswaittargetactive-поведінка"></a>
### Поведінка

- Читається черга всього клієнта. Якщо одночасно працюють кілька процедур, враховуються відповіді кожної з них.
- Нуль означає лише відсутність очікуваної відповіді. Він не підтверджує успішне застосування навички або заклинання на сервері.

<a name="uo-iswaittargetactive-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-iswaittargetactive-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-iswaittargetactive-1-перевірити-підготовку--прямий-скрипт"></a>
#### 1. Перевірити підготовку – прямий скрипт

**Параметри та порядок виконання:**

- Після WaitTargetSelf і до серверного target очікується 1.
- CancelWaitTarget прибирає чергу; наступна перевірка дасть 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="uo-iswaittargetactive-2-обмежено-дочекатися-витрачання-відповіді--функція-сценарію"></a>
#### 2. Обмежено дочекатися витрачання відповіді – функція сценарію

**Параметри та порядок виконання:**

- Параметрів перевірки немає. UO.Wait=50 мс, максимум 20 очікувань.
- При відповіді, що залишилася, він скасовується. Перевірку результату серверної дії додайте окремо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswaittargetactive-3-показати-різницю-між-чергою-та-прицілом--клас-сценарію"></a>
#### 3. Показати різницю між чергою та прицілом – клас сценарію

**Параметри та порядок виконання:**

- Перший рядок показує відкладені відповіді, другий стан прицілу.
- Можлива черга без курсору та курсор без черги; ці значення не взаємозамінні.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswaittargetactive-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttarget"></a>
## UO.LastTarget

[Українська](UO-Topic-targeting#uo-lasttarget) · [Русский](RU-UO-Topic-targeting#uo-lasttarget) · [English](EN-UO-Topic-targeting#uo-lasttarget) · [Deutsch](DE-UO-Topic-targeting#uo-lasttarget) · [Français](FR-UO-Topic-targeting#uo-lasttarget) · [Italiano](IT-UO-Topic-targeting#uo-lasttarget) · [Español](ES-UO-Topic-targeting#uo-lasttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttarget) · [日本語](JA-UO-Topic-targeting#uo-lasttarget) · [한국어](KO-UO-Topic-targeting#uo-lasttarget)

<a name="uo-lasttarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.LastTarget();
```

Читає serial останньої збереженої мети-об'єкта.

<a name="uo-lasttarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-lasttarget-повернене-значення"></a>
### Повернене значення

"int" - "serial"/ "ID", не "type" і не "bool". 0 означає відсутність мети-об'єкта; земля та статика теж мають serial 0, хоча координати можуть бути збережені. Усі 32 біта зберігаються. Для перевірки ненульового ID використовуйте != 0, не > 0 або == true.

<a name="uo-lasttarget-поведінка"></a>
### Поведінка

- Без параметрів. Не включає приціл, не вибирає нову мету, не атакує та не відправляє пакети. LastTarget відрізняється від LastAttack та LastStatus. Звичайний вибір self не замінює останню мету; явний ClientMarkChar може змінити її.
- При SetEntity зберігаються відомі Entity.X/Y; для предмета в контейнері можуть бути координати вмісту. SetLand/SetStatic зберігають світові X/Y вибраної точки. Подальший рух/видалення об'єкта не змінює збережені координати. Для поточної позиції використовуйте GetX/GetY(serial).
- Clear та World.Clear скидають запис, у тому числі коли скрипти зберігаються. Невідомий serial у явній установці не успадковує попередні X/Y: вони стають 0. Це не гарантує існування цілі на сервері.
- Читання serial та X/Y окремими командами не атомарне. Для мети-об'єкта LastTile зберігає мережеві X/Y=65535; це не збережена позиція об'єкта. Для землі/статики LastTile(1)/(2) читають вибрані X/Y. lasttarget без дужок - вбудоване живе значення, якщо не перекрито змінною.
- Виклики World.Clear ClearWorldState: скидає активний зворотний виклик, збережену ціль і пакет повтору. Звичайне скидання зберігає історію. Внутрішній TargetLast надсилає збережений пакет лише на активний цільовий сервер; без історії або для локального зворотного виклику, він нічого не надсилає та зберігає ціль. Активний зворотний виклик клієнта отримує значення null один раз як скасування: ClientTargetResponsePresent стає 1, коли відповідь порожня. Повторне повідомлення про завершений вибір не надсилається.

<a name="uo-lasttarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lasttarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="uo-lasttarget-1-прочитати-збережене-значення--прямий-скрипт"></a>
#### 1. Прочитати збережене значення – прямий скрипт

**Параметри та порядок виконання:**

- value - єдиний результат команди; HEX показує ID, Convert.ToString - координату. Виклик нічого не вибирає.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lasttarget-2-порівняти-збережену-та-поточну-позицію--функція-сценарію"></a>
#### 2. Порівняти збережену та поточну позицію – функція сценарію

**Параметри та порядок виконання:**

- id - збережений serial. Exists перевіряє наявність об'єкта перед GetX/GetY. Збережені координати та поточні можуть відрізнятися. При serial=0 приклад друкує вибрану точку, але сама 0 не доводить, що точку було обрано.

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

<a name="uo-lasttarget-3-повний-помічник-readtargetvalue---клас-сценарію"></a>
#### 3. Повний помічник ReadTargetValue - клас сценарію

**Параметри та порядок виконання:**

- minimum/maximum задають допустимий діапазон результату помічника, не параметри API. Помічник повністю визначений; -1 - його власна ознака виходу за діапазон. Для ID перевірка замість діапазону зберігає будь-який ненульовий serial, включаючи старший біт.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargetx"></a>
## UO.LastTargetX

[Українська](UO-Topic-targeting#uo-lasttargetx) · [Русский](RU-UO-Topic-targeting#uo-lasttargetx) · [English](EN-UO-Topic-targeting#uo-lasttargetx) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargetx) · [Français](FR-UO-Topic-targeting#uo-lasttargetx) · [Italiano](IT-UO-Topic-targeting#uo-lasttargetx) · [Español](ES-UO-Topic-targeting#uo-lasttargetx) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargetx) · [日本語](JA-UO-Topic-targeting#uo-lasttargetx) · [한국어](KO-UO-Topic-targeting#uo-lasttargetx)

<a name="uo-lasttargetx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.LastTargetX();
```

Читає координату X, збережену під час виборів останньої мети.

<a name="uo-lasttargetx-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-lasttargetx-повернене-значення"></a>
### Повернене значення

int - збережена координата X, не піксель екрану. До вибору/після Clear або для невідомого об'єкта - 0; реальна координата 0 теж допустима. Не bool. Для землі/статики працює і при LastTarget()=0.

<a name="uo-lasttargetx-поведінка"></a>
### Поведінка

- Без параметрів. Не включає приціл, не вибирає нову мету, не атакує та не відправляє пакети. LastTarget відрізняється від LastAttack та LastStatus. Звичайний вибір self не замінює останню мету; явний ClientMarkChar може змінити її.
- При SetEntity зберігаються відомі Entity.X/Y; для предмета в контейнері можуть бути координати вмісту. SetLand/SetStatic зберігають світові X/Y вибраної точки. Подальший рух/видалення об'єкта не змінює збережені координати. Для поточної позиції використовуйте GetX/GetY(serial).
- Clear та World.Clear скидають запис, у тому числі коли скрипти зберігаються. Невідомий serial у явній установці не успадковує попередні X/Y: вони стають 0. Це не гарантує існування цілі на сервері.
- Читання serial та X/Y окремими командами не атомарне. Для мети-об'єкта LastTile зберігає мережеві X/Y=65535; це не збережена позиція об'єкта. Для землі/статики LastTile(1)/(2) читають вибрані X/Y. lasttarget без дужок - вбудоване живе значення, якщо не перекрито змінною.
- Виклики World.Clear ClearWorldState: скидає активний зворотний виклик, збережену ціль і пакет повтору. Звичайне скидання зберігає історію. Внутрішній TargetLast надсилає збережений пакет лише на активний цільовий сервер; без історії або для локального зворотного виклику, він нічого не надсилає та зберігає ціль. Активний зворотний виклик клієнта отримує значення null один раз як скасування: ClientTargetResponsePresent стає 1, коли відповідь порожня. Повторне повідомлення про завершений вибір не надсилається.

<a name="uo-lasttargetx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lasttargetx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="uo-lasttargetx-1-прочитати-збережене-значення--прямий-скрипт"></a>
#### 1. Прочитати збережене значення – прямий скрипт

**Параметри та порядок виконання:**

- value - єдиний результат команди; HEX показує ID, Convert.ToString - координату. Виклик нічого не вибирає.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargetx-2-порівняти-збережену-та-поточну-позицію--функція-сценарію"></a>
#### 2. Порівняти збережену та поточну позицію – функція сценарію

**Параметри та порядок виконання:**

- id - збережений serial. Exists перевіряє наявність об'єкта перед GetX/GetY. Збережені координати та поточні можуть відрізнятися. При serial=0 приклад друкує вибрану точку, але сама 0 не доводить, що точку було обрано.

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

<a name="uo-lasttargetx-3-повний-помічник-readtargetvalue---клас-сценарію"></a>
#### 3. Повний помічник ReadTargetValue - клас сценарію

**Параметри та порядок виконання:**

- minimum/maximum задають допустимий діапазон результату помічника, не параметри API. Помічник повністю визначений; -1 - його власна ознака виходу за діапазон. Для ID перевірка замість діапазону зберігає будь-який ненульовий serial, включаючи старший біт.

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
<a name="uo-lasttargetx-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargety"></a>
## UO.LastTargetY

[Українська](UO-Topic-targeting#uo-lasttargety) · [Русский](RU-UO-Topic-targeting#uo-lasttargety) · [English](EN-UO-Topic-targeting#uo-lasttargety) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargety) · [Français](FR-UO-Topic-targeting#uo-lasttargety) · [Italiano](IT-UO-Topic-targeting#uo-lasttargety) · [Español](ES-UO-Topic-targeting#uo-lasttargety) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargety) · [日本語](JA-UO-Topic-targeting#uo-lasttargety) · [한국어](KO-UO-Topic-targeting#uo-lasttargety)

<a name="uo-lasttargety-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.LastTargetY();
```

Читає координату Y, збережену під час виборів останньої мети.

<a name="uo-lasttargety-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-lasttargety-повернене-значення"></a>
### Повернене значення

int - збережена координата Y, не піксель екрану. До вибору/після Clear або для невідомого об'єкта - 0; реальна координата 0 теж допустима. Не bool. Для землі/статики працює і при LastTarget()=0.

<a name="uo-lasttargety-поведінка"></a>
### Поведінка

- Без параметрів. Не включає приціл, не вибирає нову мету, не атакує та не відправляє пакети. LastTarget відрізняється від LastAttack та LastStatus. Звичайний вибір self не замінює останню мету; явний ClientMarkChar може змінити її.
- При SetEntity зберігаються відомі Entity.X/Y; для предмета в контейнері можуть бути координати вмісту. SetLand/SetStatic зберігають світові X/Y вибраної точки. Подальший рух/видалення об'єкта не змінює збережені координати. Для поточної позиції використовуйте GetX/GetY(serial).
- Clear та World.Clear скидають запис, у тому числі коли скрипти зберігаються. Невідомий serial у явній установці не успадковує попередні X/Y: вони стають 0. Це не гарантує існування цілі на сервері.
- Читання serial та X/Y окремими командами не атомарне. Для мети-об'єкта LastTile зберігає мережеві X/Y=65535; це не збережена позиція об'єкта. Для землі/статики LastTile(1)/(2) читають вибрані X/Y. lasttarget без дужок - вбудоване живе значення, якщо не перекрито змінною.
- Виклики World.Clear ClearWorldState: скидає активний зворотний виклик, збережену ціль і пакет повтору. Звичайне скидання зберігає історію. Внутрішній TargetLast надсилає збережений пакет лише на активний цільовий сервер; без історії або для локального зворотного виклику, він нічого не надсилає та зберігає ціль. Активний зворотний виклик клієнта отримує значення null один раз як скасування: ClientTargetResponsePresent стає 1, коли відповідь порожня. Повторне повідомлення про завершений вибір не надсилається.

<a name="uo-lasttargety-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lasttargety-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="uo-lasttargety-1-прочитати-збережене-значення--прямий-скрипт"></a>
#### 1. Прочитати збережене значення – прямий скрипт

**Параметри та порядок виконання:**

- value - єдиний результат команди; HEX показує ID, Convert.ToString - координату. Виклик нічого не вибирає.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargety-2-порівняти-збережену-та-поточну-позицію--функція-сценарію"></a>
#### 2. Порівняти збережену та поточну позицію – функція сценарію

**Параметри та порядок виконання:**

- id - збережений serial. Exists перевіряє наявність об'єкта перед GetX/GetY. Збережені координати та поточні можуть відрізнятися. При serial=0 приклад друкує вибрану точку, але сама 0 не доводить, що точку було обрано.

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

<a name="uo-lasttargety-3-повний-помічник-readtargetvalue---клас-сценарію"></a>
#### 3. Повний помічник ReadTargetValue - клас сценарію

**Параметри та порядок виконання:**

- minimum/maximum задають допустимий діапазон результату помічника, не параметри API. Помічник повністю визначений; -1 - його власна ознака виходу за діапазон. Для ID перевірка замість діапазону зберігає будь-який ненульовий serial, включаючи старший біт.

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
<a name="uo-lasttargety-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttile"></a>
## UO.LastTile

[Українська](UO-Topic-targeting#uo-lasttile) · [Русский](RU-UO-Topic-targeting#uo-lasttile) · [English](EN-UO-Topic-targeting#uo-lasttile) · [Deutsch](DE-UO-Topic-targeting#uo-lasttile) · [Français](FR-UO-Topic-targeting#uo-lasttile) · [Italiano](IT-UO-Topic-targeting#uo-lasttile) · [Español](ES-UO-Topic-targeting#uo-lasttile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttile) · [日本語](JA-UO-Topic-targeting#uo-lasttile) · [한국어](KO-UO-Topic-targeting#uo-lasttile)

<a name="uo-lasttile-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Читає збережену останню tile-мету.

<a name="uo-lasttile-параметри"></a>
### Параметри

- `index` — Необов'язковий int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Поза діапазоном - 0. Без індексу повертається рядок всього запису.

<a name="uo-lasttile-повернене-значення"></a>
### Повернене значення

Без аргументів string "graphic X Y Z" з десятковими полями; з index - int одного поля. Відсутній/короткий запис доповнюється нулями.

<a name="uo-lasttile-поведінка"></a>
### Поведінка

- NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.
- Команда тільки читає збережену tile-мету; не створює target та не вибирає нову клітинку. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

<a name="uo-lasttile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lasttile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="uo-lasttile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережену останню tile-мету.

```csharp
UO.Print(UO.LastTile());
```

<a name="uo-lasttile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.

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

<a name="uo-lasttile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Команда тільки читає збережену tile-мету; не створює target та не вибирає нову клітинку. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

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
<a name="uo-lasttile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Параметри:** `index` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Внутрішній код реалізації, не самостійний скрипт.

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

---

<a name="uo-target"></a>
## UO.Target

[Українська](UO-Topic-targeting#uo-target) · [Русский](RU-UO-Topic-targeting#uo-target) · [English](EN-UO-Topic-targeting#uo-target) · [Deutsch](DE-UO-Topic-targeting#uo-target) · [Français](FR-UO-Topic-targeting#uo-target) · [Italiano](IT-UO-Topic-targeting#uo-target) · [Español](ES-UO-Topic-targeting#uo-target) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-target) · [日本語](JA-UO-Topic-targeting#uo-target) · [한국어](KO-UO-Topic-targeting#uo-target)

<a name="uo-target-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Скасовує/ставить очікувану мету або відправляє явний target-пакет.

<a name="uo-target-параметри"></a>
### Параметри

- `object` — Один аргумент: serial/аліас ставиться через WaitTargetObject. Без аргументів - CancelTarget.
- `targetKey` — У формах 2/7 аргументів int ID target-запиту, зазвичай UO.TargetID(). Він передається прямо в пакет, не є keypress.
- `target` - Форма 2: serial/аліас або "lasttile". Форма 7: serial об'єкта; "ground" залишає serial=0.
- `targetType` — Тільки форма 7: протокольний тип target, зазвичай 0 об'єкт, 1 tile. Наводиться до byte.
- `type` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `x` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `y` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `z` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.

<a name="uo-target-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-target-поведінка"></a>
### Поведінка

- Форми без аргументів/з одним йдуть по ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.
- У формі 2 "lasttile" бере graphic/X/Y/Z збереженої tile-мети; її відсутність виводить повідомлення. Невідомий аліас об'єкта також виводить повідомлення. Форма 7 при targetType=0 намагається дозволити serial; інші типи залишають serial = 0 ⟧.
- Bridge.Target не перевіряє активний cursor/збіг targetKey; передайте актуальний ID. Не використовуйте старий key від попереднього запиту. Виклик не чекає на прийняття сервером.
- Явні форми 2/7 аргументів відправляють пакет безпосередньо: негативний serial стає 0, targetKey наводиться до uint; ця гілка не очищає локальний cursor/черга і не оновлює TicksTarget. TargetToObject/TargetToTile для активного прицілу клієнта використовують інший шлях.

<a name="uo-target-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-target-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="uo-target-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Скасовує/ставить очікувану мету або відправляє явний target-пакет.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="uo-target-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Форми без аргументів/з одним йдуть по ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-target-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge.Target не перевіряє активний cursor/збіг targetKey; передайте актуальний ID. Не використовуйте старий key від попереднього запиту. Виклик не чекає на прийняття сервером.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-target-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Параметри:** `object` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Параметри:** `targetKey` (Any), `target` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetbyresource"></a>
## UO.TargetByResource

[Українська](UO-Topic-targeting#uo-targetbyresource) · [Русский](RU-UO-Topic-targeting#uo-targetbyresource) · [English](EN-UO-Topic-targeting#uo-targetbyresource) · [Deutsch](DE-UO-Topic-targeting#uo-targetbyresource) · [Français](FR-UO-Topic-targeting#uo-targetbyresource) · [Italiano](IT-UO-Topic-targeting#uo-targetbyresource) · [Español](ES-UO-Topic-targeting#uo-targetbyresource) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetbyresource) · [日本語](JA-UO-Topic-targeting#uo-targetbyresource) · [한국어](KO-UO-Topic-targeting#uo-targetbyresource)

<a name="uo-targetbyresource-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.

<a name="uo-targetbyresource-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `resource` — Graphic/type предмета для пошуку, дозволяється ResolveType; це не номер поля resource із Pascal API.

<a name="uo-targetbyresource-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-targetbyresource-поведінка"></a>
### Поведінка

- У цій реалізації FindType(ResolveType(Resource), -1, 0, -1, true) шукає предмет. Якщо found != 0, спочатку bridge.WaitTargetObject(ObjID), потім bridge.UseObject(found).
- Нічого не знайдено – нічого не ставиться та не використовується. Команда не надсилає окремий resource-target-пакет; scope=0 вибирає предмети з RootContainer=Player.Serial, включаючи вміст інвентарю/екіпірування; recursive=true передається bridge, але ця гілка scope0 сама використовує RootContainer.

<a name="uo-targetbyresource-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targetbyresource-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- У цій реалізації FindType(ResolveType(Resource), -1, 0, -1, true) шукає предмет. Якщо found != 0, спочатку bridge.WaitTargetObject(ObjID), потім bridge.UseObject(found).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetbyresource-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Нічого не знайдено – нічого не ставиться та не використовується. Команда не надсилає окремий resource-target-пакет; scope=0 вибирає предмети з RootContainer=Player.Serial, включаючи вміст інвентарю/екіпірування; recursive=true передається bridge, але ця гілка scope0 сама використовує RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetbyresource-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Параметри:** `objID` (Any), `resource` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetid"></a>
## UO.TargetID

[Українська](UO-Topic-targeting#uo-targetid) · [Русский](RU-UO-Topic-targeting#uo-targetid) · [English](EN-UO-Topic-targeting#uo-targetid) · [Deutsch](DE-UO-Topic-targeting#uo-targetid) · [Français](FR-UO-Topic-targeting#uo-targetid) · [Italiano](IT-UO-Topic-targeting#uo-targetid) · [Español](ES-UO-Topic-targeting#uo-targetid) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetid) · [日本語](JA-UO-Topic-targeting#uo-targetid) · [한국어](KO-UO-Topic-targeting#uo-targetid)

<a name="uo-targetid-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.TargetID();
```

Читає ідентифікатор поточного курсору цілі.

<a name="uo-targetid-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-targetid-повернене-значення"></a>
### Повернене значення

int - 32 біта ID курсора, а не serial останнього об'єкта. За відсутності курсору повертається 0. Якщо старший біт встановлено, int негативний; Int2Hex зберігає його біти. Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не використовується.

<a name="uo-targetid-поведінка"></a>
### Поведінка

- LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID - до запиту мети. Ці значення не можна замінювати одне одним.

<a name="uo-targetid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targetid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetid-1-вивести-id-активного-курсору---прямий-скрипт"></a>
#### 1. Вивести ID активного курсору - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Int2Hex дозволяє бачити всі біти ID, включаючи старший біт.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetid-2-розрізнити-два-види-id---функція-сценарію"></a>
#### 2. Розрізнити два види ID - функція сценарію

**Параметри та порядок виконання:**

- cursor - ID прицілу, object - serial об'єкта.
- У TargetToObject передають object, а не cursor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="uo-targetid-3-перевірити-після-очікування--клас-сценарію"></a>
#### 3. Перевірити після очікування – клас сценарію

**Параметри та порядок виконання:**

- 1000 - тайм-аут очікування в мілісекундах.
- Ознакою появи є результат WaitForTarget; знак cursor для цього не перевіряється.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetpresent"></a>
## UO.TargetPresent

[Українська](UO-Topic-targeting#uo-targetpresent) · [Русский](RU-UO-Topic-targeting#uo-targetpresent) · [English](EN-UO-Topic-targeting#uo-targetpresent) · [Deutsch](DE-UO-Topic-targeting#uo-targetpresent) · [Français](FR-UO-Topic-targeting#uo-targetpresent) · [Italiano](IT-UO-Topic-targeting#uo-targetpresent) · [Español](ES-UO-Topic-targeting#uo-targetpresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetpresent) · [日本語](JA-UO-Topic-targeting#uo-targetpresent) · [한국어](KO-UO-Topic-targeting#uo-targetpresent)

<a name="uo-targetpresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.TargetPresent();
```

Перевіряє наявність активного курсора вибору мети клієнта.

<a name="uo-targetpresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-targetpresent-повернене-значення"></a>
### Повернене значення

int 1 — TargetManager.IsTargeting встановлений; 0 — активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-targetpresent-поведінка"></a>
### Поведінка

- Читає стан один раз; не чекає появи курсору.
- Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targetpresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targetpresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetpresent-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

<a name="uo-targetpresent-2-скасувати-відкритий-курсор--функція-сценарію"></a>
#### 2. Скасувати відкритий курсор – функція сценарію

**Параметри та порядок виконання:**

- Умову перевіряє активний курсор.
- CancelTarget у цьому клієнті також очищає підготовлені відповіді.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetpresent-3-після-запиту-ігрової-дії-клас-сценарію"></a>
#### 3. Після запиту ігрової дії клас сценарію

**Параметри та порядок виконання:**

- UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
- TargetToObject відповідає лише на активний серверний target; при тайм-ауті гілка не виконується.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetpresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targetpresent-uotargetpresent--uotargetpresent"></a>
#### `UO.TargetPresent()` — `UO.TargetPresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-08fc82ffa4885afa).
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoobject"></a>
## UO.TargetToObject

[Українська](UO-Topic-targeting#uo-targettoobject) · [Русский](RU-UO-Topic-targeting#uo-targettoobject) · [English](EN-UO-Topic-targeting#uo-targettoobject) · [Deutsch](DE-UO-Topic-targeting#uo-targettoobject) · [Français](FR-UO-Topic-targeting#uo-targettoobject) · [Italiano](IT-UO-Topic-targeting#uo-targettoobject) · [Español](ES-UO-Topic-targeting#uo-targettoobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoobject) · [日本語](JA-UO-Topic-targeting#uo-targettoobject) · [한국어](KO-UO-Topic-targeting#uo-targettoobject)

<a name="uo-targettoobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetToObject(object? objID);
```

Негайно відповідає вже активний серверний приціл serial об'єкта.

<a name="uo-targettoobject-параметри"></a>
### Параметри

- `objID` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0.

<a name="uo-targettoobject-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-targettoobject-поведінка"></a>
### Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Сервер визначає допустимість цілі. Для відсутнього у пам'яті serial відправляється ID з нульовими полями графіки/координат.

<a name="uo-targettoobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targettoobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

<a name="uo-targettoobject-1-відповісти-на-відкритий-приціл--прямий-скрипт"></a>
#### 1. Відповісти на відкритий приціл – прямий скрипт

**Параметри та порядок виконання:**

- Параметри задають самого персонажа.
- У чергу майбутніх прицілів нічого не додається.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-2-спочатку-дочекатися-прицілу--функція-сценарію"></a>
#### 2. Спочатку дочекатися прицілу – функція сценарію

**Параметри та порядок виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-3-перевірити-відсутність-відкладеної-відповіді--клас-сценарію"></a>
#### 3. Перевірити відсутність відкладеної відповіді – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targettoobject-uotargettoobjectobjid--uotargettoobjectany"></a>
#### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettotile"></a>
## UO.TargetToTile

[Українська](UO-Topic-targeting#uo-targettotile) · [Русский](RU-UO-Topic-targeting#uo-targettotile) · [English](EN-UO-Topic-targeting#uo-targettotile) · [Deutsch](DE-UO-Topic-targeting#uo-targettotile) · [Français](FR-UO-Topic-targeting#uo-targettotile) · [Italiano](IT-UO-Topic-targeting#uo-targettotile) · [Español](ES-UO-Topic-targeting#uo-targettotile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettotile) · [日本語](JA-UO-Topic-targeting#uo-targettotile) · [한국어](KO-UO-Topic-targeting#uo-targettotile)

<a name="uo-targettotile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetToTile(object? tile, object? x, object? y, object? z);
```

Негайно відповідає вже активний серверний приціл координатами тайла.

<a name="uo-targettotile-параметри"></a>
### Параметри

- `tile` — Graphic/type тайла, 0..65535, не serial. Нуль позначає координатну мету без зазначеної графіки.
- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

<a name="uo-targettotile-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-targettotile-поведінка"></a>
### Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Ціль з graphic=0 вимагає координатного прицілу; предметний приціл не сприймає землю.

<a name="uo-targettotile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targettotile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

<a name="uo-targettotile-1-відповісти-на-відкритий-приціл--прямий-скрипт"></a>
#### 1. Відповісти на відкритий приціл – прямий скрипт

**Параметри та порядок виконання:**

- Параметри задають приклад реальної точки: замініть координати та graphic потрібними значеннями.
- У чергу майбутніх прицілів нічого не додається.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-2-спочатку-дочекатися-прицілу--функція-сценарію"></a>
#### 2. Спочатку дочекатися прицілу – функція сценарію

**Параметри та порядок виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-3-перевірити-відсутність-відкладеної-відповіді--клас-сценарію"></a>
#### 3. Перевірити відсутність відкладеної відповіді – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettotile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targettotile-uotargettotiletile-x-y-z--uotargettotileanyanyanyany"></a>
#### `UO.TargetToTile(tile, x, y, z)` — `UO.TargetToTile(Any,Any,Any,Any)`

**Параметри:** `tile` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-24ad0fd53c70d6a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoxyz"></a>
## UO.TargetToXYZ

[Українська](UO-Topic-targeting#uo-targettoxyz) · [Русский](RU-UO-Topic-targeting#uo-targettoxyz) · [English](EN-UO-Topic-targeting#uo-targettoxyz) · [Deutsch](DE-UO-Topic-targeting#uo-targettoxyz) · [Français](FR-UO-Topic-targeting#uo-targettoxyz) · [Italiano](IT-UO-Topic-targeting#uo-targettoxyz) · [Español](ES-UO-Topic-targeting#uo-targettoxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoxyz) · [日本語](JA-UO-Topic-targeting#uo-targettoxyz) · [한국어](KO-UO-Topic-targeting#uo-targettoxyz)

<a name="uo-targettoxyz-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Негайно відповідає вже активний серверний приціл координатами тайла.

<a name="uo-targettoxyz-параметри"></a>
### Параметри

- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

<a name="uo-targettoxyz-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-targettoxyz-поведінка"></a>
### Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Ціль з graphic=0 вимагає координатного прицілу; предметний приціл не сприймає землю.

<a name="uo-targettoxyz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targettoxyz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="uo-targettoxyz-1-відповісти-на-відкритий-приціл--прямий-скрипт"></a>
#### 1. Відповісти на відкритий приціл – прямий скрипт

**Параметри та порядок виконання:**

- Параметри задають приклад реальної точки: замініть координати та graphic потрібними значеннями.
- У чергу майбутніх прицілів нічого не додається.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-2-спочатку-дочекатися-прицілу--функція-сценарію"></a>
#### 2. Спочатку дочекатися прицілу – функція сценарію

**Параметри та порядок виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-3-перевірити-відсутність-відкладеної-відповіді--клас-сценарію"></a>
#### 3. Перевірити відсутність відкладеної відповіді – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoxyz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targeting"></a>
## UO.Targeting

[Українська](UO-Topic-targeting#uo-targeting) · [Русский](RU-UO-Topic-targeting#uo-targeting) · [English](EN-UO-Topic-targeting#uo-targeting) · [Deutsch](DE-UO-Topic-targeting#uo-targeting) · [Français](FR-UO-Topic-targeting#uo-targeting) · [Italiano](IT-UO-Topic-targeting#uo-targeting) · [Español](ES-UO-Topic-targeting#uo-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targeting) · [日本語](JA-UO-Topic-targeting#uo-targeting) · [한국어](KO-UO-Topic-targeting#uo-targeting)

<a name="uo-targeting-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Targeting();
```

Перевіряє наявність активного курсора вибору мети клієнта.

<a name="uo-targeting-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-targeting-повернене-значення"></a>
### Повернене значення

int 1 — TargetManager.IsTargeting встановлений; 0 — активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-targeting-поведінка"></a>
### Поведінка

- Читає стан один раз; не чекає появи курсору.
- Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targeting-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-targeting-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="uo-targeting-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="uo-targeting-2-скасувати-відкритий-курсор--функція-сценарію"></a>
#### 2. Скасувати відкритий курсор – функція сценарію

**Параметри та порядок виконання:**

- Умову перевіряє активний курсор.
- CancelTarget у цьому клієнті також очищає підготовлені відповіді.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targeting-3-після-запиту-ігрової-дії-клас-сценарію"></a>
#### 3. Після запиту ігрової дії клас сценарію

**Параметри та порядок виконання:**

- UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
- TargetToObject відповідає лише на активний серверний target; при тайм-ауті гілка не виконується.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targeting-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tickstarget"></a>
## UO.TicksTarget

[Українська](UO-Topic-targeting#uo-tickstarget) · [Русский](RU-UO-Topic-targeting#uo-tickstarget) · [English](EN-UO-Topic-targeting#uo-tickstarget) · [Deutsch](DE-UO-Topic-targeting#uo-tickstarget) · [Français](FR-UO-Topic-targeting#uo-tickstarget) · [Italiano](IT-UO-Topic-targeting#uo-tickstarget) · [Español](ES-UO-Topic-targeting#uo-tickstarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-tickstarget) · [日本語](JA-UO-Topic-targeting#uo-tickstarget) · [한국어](KO-UO-Topic-targeting#uo-tickstarget)

<a name="uo-tickstarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksTarget();
```

Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.

<a name="uo-tickstarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-tickstarget-повернене-значення"></a>
### Повернене значення

int - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime. До першої такої підготовки - "0". Це позначка, не тривалість очікування, не мілісекунди і не ID цілі.

<a name="uo-tickstarget-поведінка"></a>
### Поведінка

- Безпосередні TargetToObject/TargetToTile/TargetToXYZ не готують чергу і цю позначку не оновлюють.
- Деякі команди пошуку відповідають безпосередньо через bridge; TicksTarget не є універсальним часом будь-якої зміни target.

<a name="uo-tickstarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tickstarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="uo-tickstarget-1-запамятати-момент-підготовки--прямий-скрипт"></a>
#### 1. Запам'ятати момент підготовки – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; WaitTargetSelf оновлює позначку.
- stamp вимірюється десятими частками секунди.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="uo-tickstarget-2-обчислити-минулий-час--функція-сценарію"></a>
#### 2. Обчислити минулий час – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait=250 мілісекунд.
- Через дискретність позначки elapsed зазвичай 2 або 3, а не 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-tickstarget-3-переконатись-у-однаковому-часі-для-числового-serial--клас-сценарію"></a>
#### 3. Переконатись у однаковому часі для числового serial — клас сценарію

**Параметри та порядок виконання:**

- selfId - int serial свого персонажа.
- Числова форма оновлює позначку як рядкова; параметрів у TicksTarget немає.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tickstarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[Українська](UO-Topic-targeting#uo-waitforclienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-waitforclienttargetresponse) · [English](EN-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitforclienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-waitforclienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)

<a name="uo-waitforclienttargetresponse-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.

<a name="uo-waitforclienttargetresponse-параметри"></a>
### Параметри

- `maxWaitTimeMS` — Максимальний час у мілісекундах. 0 та негативні значення дають одну перевірку, без нескінченного очікування.

<a name="uo-waitforclienttargetresponse-повернене-значення"></a>
### Повернене значення

int 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно перевіряйте довжину ClientTargetResponse. При 0 сам курсор не закривається автоматично.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-waitforclienttargetresponse-поведінка"></a>
### Поведінка

- Очікування проходить у потоці скрипта з інтервалом до 25 мс і переривається зупинкою скрипта.
- Без попереднього ClientRequest* новий вибір не розпочинається.

<a name="uo-waitforclienttargetresponse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitforclienttargetresponse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitforclienttargetresponse-1-вибрати-предмет-чи-персонажа---прямий-скрипт"></a>
#### 1. Вибрати предмет чи персонажа - прямий скрипт

**Параметри та порядок виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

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

<a name="uo-waitforclienttargetresponse-2-прочитати-координати-вибраного-тайла--функція-сценарію"></a>
#### 2. Прочитати координати вибраного тайла – функція сценарію

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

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

<a name="uo-waitforclienttargetresponse-3-відокремити-тайм-аут-від-повної-структури-відповіді--клас-сценарію"></a>
#### 3. Відокремити тайм-аут від повної структури відповіді – клас сценарію

**Параметри та порядок виконання:**

- Тайм-аут задається у мілісекундах. Успішне очікування означає відповідь, зміст якої треба перевірити окремо.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitforclienttargetresponse-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**Параметри:** `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitfortarget"></a>
## UO.WaitForTarget

[Українська](UO-Topic-targeting#uo-waitfortarget) · [Русский](RU-UO-Topic-targeting#uo-waitfortarget) · [English](EN-UO-Topic-targeting#uo-waitfortarget) · [Deutsch](DE-UO-Topic-targeting#uo-waitfortarget) · [Français](FR-UO-Topic-targeting#uo-waitfortarget) · [Italiano](IT-UO-Topic-targeting#uo-waitfortarget) · [Español](ES-UO-Topic-targeting#uo-waitfortarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitfortarget) · [日本語](JA-UO-Topic-targeting#uo-waitfortarget) · [한국어](KO-UO-Topic-targeting#uo-waitfortarget)

<a name="uo-waitfortarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitForTarget(object? maxWaitTimeMS);
```

Чекає на появу активного курсора мети в межах тайм-ауту.

<a name="uo-waitfortarget-параметри"></a>
### Параметри

- `maxWaitTimeMS` — Максимальне очікування в мілісекундах. Нуль та негативні значення дають одну негайну перевірку; це не нескінченне очікування.

<a name="uo-waitfortarget-повернене-значення"></a>
### Повернене значення

int 1 - курсор був активний під час перевірки; 0 - тайм-аут без курсору. Локальний callback-приціл також задовольняє цю перевірку. Це не підтвердження застосування підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-waitfortarget-поведінка"></a>
### Поведінка

- Перевірка виконується з паузами до 25 мс у потоці скрипту і може бути перервана його зупинкою.
- Сам метод не створює приціл і не вибирає ціль.

<a name="uo-waitfortarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitfortarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitForTarget(3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitfortarget-1-чекати-на-приціл-навички--прямий-скрипт"></a>
#### 1. Чекати на приціл навички — прямий скрипт

**Параметри та порядок виконання:**

- MaxWaitTimeMS=3000, потім вибирається self.
- WaitTargetSelf заздалегідь не ставиться: цей приклад відповідає явно.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitfortarget-2-одна-перевірка--функція-сценарію"></a>
#### 2. Одна перевірка – функція сценарію

**Параметри та порядок виконання:**

- MaxWaitTimeMS=0.
- ready - 1 або 0; ніякої тривалої паузи немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

<a name="uo-waitfortarget-3-обробити-тайм-аут--клас-сценарію"></a>
#### 3. Обробити тайм-аут – клас сценарію

**Параметри та порядок виконання:**

- 500 - половина секунди.
- Відсутність прицілу може означати відмову дії або її автоматичну обробку: звіряйте ігровий журнал.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitfortarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitfortarget-uowaitfortargetmaxwaittimems--uowaitfortargetany"></a>
#### `UO.WaitForTarget(maxWaitTimeMS)` — `UO.WaitForTarget(Any)`

**Параметри:** `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-65df593943a129e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittarget"></a>
## UO.WaitTarget

[Українська](UO-Topic-targeting#uo-waittarget) · [Русский](RU-UO-Topic-targeting#uo-waittarget) · [English](EN-UO-Topic-targeting#uo-waittarget) · [Deutsch](DE-UO-Topic-targeting#uo-waittarget) · [Français](FR-UO-Topic-targeting#uo-waittarget) · [Italiano](IT-UO-Topic-targeting#uo-waittarget) · [Español](ES-UO-Topic-targeting#uo-waittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittarget) · [日本語](JA-UO-Topic-targeting#uo-waittarget) · [한국어](KO-UO-Topic-targeting#uo-waittarget)

<a name="uo-waittarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

<a name="uo-waittarget-параметри"></a>
### Параметри

- `target` — Позитивний дозволений serial/аліас ставиться безпосередньо, інші параметри ігноруються. 0 або -1 включає пошук; інший числовий sentinel скасовує наступну мету.
- `type` - Необов'язковий graphic/type або маска типів; -1 без обмеження. Іменовані типи дозволяє ResolveType/ParseTypeMask.
- `color` — Необов'язковий hue: -1 або 0xFFFF без обмеження.
- `distance` — необов'язковий максимум відстані у клітинах; за замовчуванням GetFindDistance. Розбір ResolveCompactDistance допускає спеціальні значення згідно з налаштуваннями пошуку.
- `notoriety` — Необов'язковий номер/маска notoriety. Непорожня маска обмежує кандидатів Mobile; без неї розглядаються mobiles та world items.
- `nearest` — Необов'язковий bool, за замовчуванням true: сортує на відстані, потім serial.
- `maxZ` — Необов'язковий максимум abs(Z-selfZ), за замовчуванням GetFindVertical.

<a name="uo-waittarget-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waittarget-поведінка"></a>
### Поведінка

- Під час пошуку виключає self, serial=0, звичайний ignore list та вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.
- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel – повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

<a name="uo-waittarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="uo-waittarget-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

```csharp
UO.WaitTarget("self");
```

<a name="uo-waittarget-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Під час пошуку виключає self, serial=0, звичайний ignore list та вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="uo-waittarget-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel – повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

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
<a name="uo-waittarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Параметри:** `target` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Параметри:** `target` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F.md#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetground"></a>
## UO.WaitTargetGround

[Українська](UO-Topic-targeting#uo-waittargetground) · [Русский](RU-UO-Topic-targeting#uo-waittargetground) · [English](EN-UO-Topic-targeting#uo-waittargetground) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetground) · [Français](FR-UO-Topic-targeting#uo-waittargetground) · [Italiano](IT-UO-Topic-targeting#uo-waittargetground) · [Español](ES-UO-Topic-targeting#uo-waittargetground) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetground) · [日本語](JA-UO-Topic-targeting#uo-waittargetground) · [한국어](KO-UO-Topic-targeting#uo-waittargetground)

<a name="uo-waittargetground-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Шукає річ graphic/hue та ставить його у чергу наступної мети.

<a name="uo-waittargetground-параметри"></a>
### Параметри

- `type` - Graphic/type int, hex-рядок або встановлений іменований type. Це не serial предмет.
- `color` - Необов'язковий int hue; за замовчуванням -1 - будь-який колір.

<a name="uo-waittargetground-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waittargetground-поведінка"></a>
### Поведінка

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

<a name="uo-waittargetground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає річ graphic/hue та ставить його у чергу наступної мети.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetground-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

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
<a name="uo-waittargetground-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Параметри:** `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Внутрішній код реалізації, не самостійний скрипт.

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

---

<a name="uo-waittargetlast"></a>
## UO.WaitTargetLast

[Українська](UO-Topic-targeting#uo-waittargetlast) · [Русский](RU-UO-Topic-targeting#uo-waittargetlast) · [English](EN-UO-Topic-targeting#uo-waittargetlast) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetlast) · [Français](FR-UO-Topic-targeting#uo-waittargetlast) · [Italiano](IT-UO-Topic-targeting#uo-waittargetlast) · [Español](ES-UO-Topic-targeting#uo-waittargetlast) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetlast) · [日本語](JA-UO-Topic-targeting#uo-waittargetlast) · [한국어](KO-UO-Topic-targeting#uo-waittargetlast)

<a name="uo-waittargetlast-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetLast();
```

Готує відповідь на наступний серверний приціл через аліас lasttarget.

<a name="uo-waittargetlast-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-waittargetlast-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-waittargetlast-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="uo-waittargetlast-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetlast-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-1-підготувати-мету---прямий-скрипт"></a>
#### 1. Підготувати мету - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; використовується lasttarget.
- Команда не відкриває приціл і сама не виконує дію.

```csharp
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-2-перевірити-наявність-вибраного-обєкта--функція-сценарію"></a>
#### 2. Перевірити наявність вибраного об'єкта – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вирішуватися в завантаженого персонажа для цього навички.
- Перевірка Exists відсіює невідомий об'єкт; вибір типу об'єкта та допустимість навички залишаються умовами скрипту.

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

<a name="uo-waittargetlast-3-скасувати-підготовлену-мету---клас-сценарію"></a>
#### 3. Скасувати підготовлену мету - клас сценарію

**Параметри та порядок виконання:**

- IsWaitTargetActive перевіряє чергу відповідей.
- CancelWaitTarget знімає підготовку, не закриваючи вже відкритий приціл користувача.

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
<a name="uo-waittargetlast-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobject"></a>
## UO.WaitTargetObject

[Українська](UO-Topic-targeting#uo-waittargetobject) · [Русский](RU-UO-Topic-targeting#uo-waittargetobject) · [English](EN-UO-Topic-targeting#uo-waittargetobject) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobject) · [Français](FR-UO-Topic-targeting#uo-waittargetobject) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobject) · [Español](ES-UO-Topic-targeting#uo-waittargetobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobject) · [日本語](JA-UO-Topic-targeting#uo-waittargetobject) · [한국어](KO-UO-Topic-targeting#uo-waittargetobject)

<a name="uo-waittargetobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

Готує одну чи дві послідовні відповіді serial на серверні приціли.

<a name="uo-waittargetobject-параметри"></a>
### Параметри

- `objID / id1 / id2` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Єдиний аргумент ставить одну мету. Числова та рядкова форми оновлюють TicksTarget однаково.
- `objID` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Єдиний аргумент ставить одну мету. Числова та рядкова форми оновлюють TicksTarget однаково.
- `id1` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Перша мета форми із двома рядками.
- `id2` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Друга мета форми із двома рядками; застосовується до наступного окремого прицілу.

<a name="uo-waittargetobject-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-waittargetobject-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="uo-waittargetobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="uo-waittargetobject-1-попередньо-вибрати-себе-для-навички---прямий-скрипт"></a>
#### 1. Попередньо вибрати себе для навички - прямий скрипт

**Параметри та порядок виконання:**

- id="self" - serial свого персонажа. CancelWaitTarget прибирає раніше підготовлені відповіді.
- UseSkill запитує навичку; його серверний приціл отримує підготовлену мету.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="uo-waittargetobject-2-вибрати-відомий-обєкт-за-числовим-serial---функція-сценарію"></a>
#### 2. Вибрати відомий об'єкт за числовим serial - функція сценарію

**Параметри та порядок виконання:**

- objectId - приклад serial: замініть своїм. Це не graphic/type.
- Тут ціль лише підготовлена. Наступний крок скрипта повинен викликати дію, яка дійсно очікує на target.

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

<a name="uo-waittargetobject-3-два-приціли-перший-обєкт-і-другий-обєкт--клас-сценарію"></a>
#### 3. Два приціли: перший об'єкт і другий об'єкт — клас сценарію

**Параметри та порядок виконання:**

- source та destination - попередньо задані імена AddObject. GetSerial повертає рядки, які підходять для форми id1/id2.
- Перший серверний приціл використовує перший, другий - second. Підходить тільки до дії з двома послідовними прицілами; перед іншою дією очищайте непотрібну другу мету.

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
<a name="uo-waittargetobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**Параметри:** `objID` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**Параметри:** `objID` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**Параметри:** `id1` (String), `id2` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobjecttype"></a>
## UO.WaitTargetObjectType

[Українська](UO-Topic-targeting#uo-waittargetobjecttype) · [Русский](RU-UO-Topic-targeting#uo-waittargetobjecttype) · [English](EN-UO-Topic-targeting#uo-waittargetobjecttype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobjecttype) · [Français](FR-UO-Topic-targeting#uo-waittargetobjecttype) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobjecttype) · [Español](ES-UO-Topic-targeting#uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobjecttype) · [日本語](JA-UO-Topic-targeting#uo-waittargetobjecttype) · [한국어](KO-UO-Topic-targeting#uo-waittargetobjecttype)

<a name="uo-waittargetobjecttype-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetObjectType(object? id, object? @type);
void UO.WaitTargetObjectType(object? id, object? @type, object? color);
```

Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

<a name="uo-waittargetobjecttype-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `type` — Graphic/type другого предмета, int/hex/іменований type.
- `color` - Необов'язковий hue другого предмета; -1 за замовчуванням будь-який.

<a name="uo-waittargetobjecttype-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waittargetobjecttype-поведінка"></a>
### Поведінка

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge. WaitTargetObject (first, second). Порядок цілей зберігається.
- Якщо хоча б одна мета відсутня/непозитивна — повідомлення і CancelNextTarget, обидві цілі не ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

<a name="uo-waittargetobjecttype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetobjecttype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge. WaitTargetObject (first, second). Порядок цілей зберігається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetobjecttype-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Якщо хоча б одна мета відсутня/непозитивна — повідомлення і CancelNextTarget, обидві цілі не ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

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
<a name="uo-waittargetobjecttype-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type--uowaittargetobjecttypeanyany"></a>
#### `UO.WaitTargetObjectType(id, type)` — `UO.WaitTargetObjectType(Any,Any)`

**Параметри:** `id` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](Runtime-Helpers-4#helper-4765b1a464e17a90).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type-color--uowaittargetobjecttypeanyanyany"></a>
#### `UO.WaitTargetObjectType(id, type, color)` — `UO.WaitTargetObjectType(Any,Any,Any)`

**Параметри:** `id` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](Runtime-Helpers-8#helper-8cc3fe90ea182ad3).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

Внутрішній код реалізації, не самостійний скрипт.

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

---

<a name="uo-waittargetself"></a>
## UO.WaitTargetSelf

[Українська](UO-Topic-targeting#uo-waittargetself) · [Русский](RU-UO-Topic-targeting#uo-waittargetself) · [English](EN-UO-Topic-targeting#uo-waittargetself) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetself) · [Français](FR-UO-Topic-targeting#uo-waittargetself) · [Italiano](IT-UO-Topic-targeting#uo-waittargetself) · [Español](ES-UO-Topic-targeting#uo-waittargetself) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetself) · [日本語](JA-UO-Topic-targeting#uo-waittargetself) · [한국어](KO-UO-Topic-targeting#uo-waittargetself)

<a name="uo-waittargetself-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetSelf();
```

Готує відповідь на наступний серверний приціл через аліас self.

<a name="uo-waittargetself-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-waittargetself-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-waittargetself-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="uo-waittargetself-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetself-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-1-підготувати-мету---прямий-скрипт"></a>
#### 1. Підготувати мету - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; використовується self.
- Команда не відкриває приціл і сама не виконує дію.

```csharp
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-2-перевірити-наявність-вибраного-обєкта--функція-сценарію"></a>
#### 2. Перевірити наявність вибраного об'єкта – функція сценарію

**Параметри та порядок виконання:**

- self повинен вирішуватися в завантаженого персонажа для цього навички.
- Перевірка Exists відсіює невідомий об'єкт; вибір типу об'єкта та допустимість навички залишаються умовами скрипту.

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

<a name="uo-waittargetself-3-скасувати-підготовлену-мету---клас-сценарію"></a>
#### 3. Скасувати підготовлену мету - клас сценарію

**Параметри та порядок виконання:**

- IsWaitTargetActive перевіряє чергу відповідей.
- CancelWaitTarget знімає підготовку, не закриваючи вже відкритий приціл користувача.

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
<a name="uo-waittargetself-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetself-uowaittargetself--uowaittargetself"></a>
#### `UO.WaitTargetSelf()` — `UO.WaitTargetSelf()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](Runtime-Helpers-D#helper-d4c5fc651b84da08).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettile"></a>
## UO.WaitTargetTile

[Українська](UO-Topic-targeting#uo-waittargettile) · [Русский](RU-UO-Topic-targeting#uo-waittargettile) · [English](EN-UO-Topic-targeting#uo-waittargettile) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettile) · [Français](FR-UO-Topic-targeting#uo-waittargettile) · [Italiano](IT-UO-Topic-targeting#uo-waittargettile) · [Español](ES-UO-Topic-targeting#uo-waittargettile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettile) · [日本語](JA-UO-Topic-targeting#uo-waittargettile) · [한국어](KO-UO-Topic-targeting#uo-waittargettile)

<a name="uo-waittargettile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetTile(object? selector);
void UO.WaitTargetTile(object? x, object? y, object? z);
void UO.WaitTargetTile(object? @type, object? x, object? y, object? z);
```

Готує координатну ціль із необов'язковою графікою тайлу.

<a name="uo-waittargettile-параметри"></a>
### Параметри

- `selector` - Тільки у формі з одним аргументом: рядок "lasttile", що повторює збережену точку.
- `type` — Graphic/type тайла, 0..65535, не serial. Нуль позначає координатну мету без зазначеної графіки. Є у формі з чотирма аргументами; у формі x/y/z дорівнює 0.
- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

<a name="uo-waittargettile-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-waittargettile-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="uo-waittargettile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargettile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="uo-waittargettile-1-координати-без-graphic--прямий-скрипт"></a>
#### 1. Координати без graphic – прямий скрипт

**Параметри та порядок виконання:**

- x=1445, y=1690, z=0; відсутній type дорівнює 0.
- Це точка світу. Команда не переміщає персонажа та не кладе предмет у гамп.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="uo-waittargettile-2-явно-вказати-graphic-тайла--функція-сценарію"></a>
#### 2. Явно вказати graphic тайла – функція сценарію.

**Параметри та порядок виконання:**

- type=0x0CCA — приклад графіки; використовуйте реальний type вибраного тайла. x/y/z – його світова позиція.
- Graphic та координати повинні описувати потрібний об'єкт картки; сервер перевіряє допустимість цілі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="uo-waittargettile-3-повторити-збережену-точку-останнього-target--клас-сценарію"></a>
#### 3. Повторити збережену точку останнього target – клас сценарію

**Параметри та порядок виконання:**

- selector допускає лише рядок lasttile без урахування регістру. Інший рядок чи число одноаргументної формі викликають помилку.
- Використовуються останні поля тайла в TargetManager. До першого вибору вони можуть бути нульовими: спочатку оберіть потрібну точку в грі. Три чи чотири аргументи дозволяють задати її явно.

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
<a name="uo-waittargettile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargettile-uowaittargettileselector--uowaittargettileany"></a>
#### `UO.WaitTargetTile(selector)` — `UO.WaitTargetTile(Any)`

**Параметри:** `selector` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](Runtime-Helpers-8#helper-8ab9f78c6f8a4f9f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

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

<a name="uo-waittargettile-uowaittargettilex-y-z--uowaittargettileanyanyany"></a>
#### `UO.WaitTargetTile(x, y, z)` — `UO.WaitTargetTile(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](Runtime-Helpers-C#helper-cbbadbdf9fb639ac).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a name="uo-waittargettile-uowaittargettiletype-x-y-z--uowaittargettileanyanyanyany"></a>
#### `UO.WaitTargetTile(type, x, y, z)` — `UO.WaitTargetTile(Any,Any,Any,Any)`

**Параметри:** `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](Runtime-Helpers-A#helper-a9bda87af54bd258).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettype"></a>
## UO.WaitTargetType

[Українська](UO-Topic-targeting#uo-waittargettype) · [Русский](RU-UO-Topic-targeting#uo-waittargettype) · [English](EN-UO-Topic-targeting#uo-waittargettype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettype) · [Français](FR-UO-Topic-targeting#uo-waittargettype) · [Italiano](IT-UO-Topic-targeting#uo-waittargettype) · [Español](ES-UO-Topic-targeting#uo-waittargettype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettype) · [日本語](JA-UO-Topic-targeting#uo-waittargettype) · [한국어](KO-UO-Topic-targeting#uo-waittargettype)

<a name="uo-waittargettype-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetType(object? @type);
void UO.WaitTargetType(object? @type, object? color);
```

Шукає річ graphic/hue та ставить його у чергу наступної мети.

<a name="uo-waittargettype-параметри"></a>
### Параметри

- `type` - Graphic/type int, hex-рядок або встановлений іменований type. Це не serial предмет.
- `color` - Необов'язковий int hue; за замовчуванням -1 - будь-який колір.

<a name="uo-waittargettype-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-waittargettype-поведінка"></a>
### Поведінка

- Область: рюкзак з рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

<a name="uo-waittargettype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargettype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає річ graphic/hue та ставить його у чергу наступної мети.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Область: рюкзак з рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargettype-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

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
<a name="uo-waittargettype-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargettype-uowaittargettypetype--uowaittargettypeany"></a>
#### `UO.WaitTargetType(type)` — `UO.WaitTargetType(Any)`

**Параметри:** `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](Runtime-Helpers-0#helper-0ea55e88db2a87cd).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a name="uo-waittargettype-uowaittargettypetype-color--uowaittargettypeanyany"></a>
#### `UO.WaitTargetType(type, color)` — `UO.WaitTargetType(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](Runtime-Helpers-B#helper-b15f43fecd5b6920).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetxyz"></a>
## UO.WaitTargetXYZ

[Українська](UO-Topic-targeting#uo-waittargetxyz) · [Русский](RU-UO-Topic-targeting#uo-waittargetxyz) · [English](EN-UO-Topic-targeting#uo-waittargetxyz) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetxyz) · [Français](FR-UO-Topic-targeting#uo-waittargetxyz) · [Italiano](IT-UO-Topic-targeting#uo-waittargetxyz) · [Español](ES-UO-Topic-targeting#uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetxyz) · [日本語](JA-UO-Topic-targeting#uo-waittargetxyz) · [한국어](KO-UO-Topic-targeting#uo-waittargetxyz)

<a name="uo-waittargetxyz-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetXYZ(object? x, object? y, object? z);
```

Готує координатну мету з graphic = 0 для наступного серверного прицілу.

<a name="uo-waittargetxyz-параметри"></a>
### Параметри

- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

<a name="uo-waittargetxyz-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="uo-waittargetxyz-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="uo-waittargetxyz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waittargetxyz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-1-вказати-точку-світу--прямий-скрипт"></a>
#### 1. Вказати точку світу — прямий скрипт

**Параметри та порядок виконання:**

- X = 1445, Y = 1690, Z = 0. Graphic дорівнює 0.
- Відповідь буде надіслано з появою серверного координатного прицілу.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-2-використовувати-точку-під-персонажем--функція-сценарію"></a>
#### 2. Використовувати точку під персонажем – функція сценарію

**Параметри та порядок виконання:**

- X/Y/Z зчитуються зі свого персонажа.
- Це координатна мета, а не object target на serial персонажа. Для останнього потрібна WaitTargetSelf.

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

<a name="uo-waittargetxyz-3-підготувати-точку-для-інструменту--клас-сценарію"></a>
#### 3. Підготувати точку для інструменту – клас сценарію

**Параметри та порядок виконання:**

- Координати замініть точкою видобутку. UseType шукає лопату type=0x0F39 будь-якого кольору в рюкзаку.
- Якщо відповідного інструменту немає, приберіть підготовку через CancelWaitTarget, перш ніж переходити до іншої дії.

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
<a name="uo-waittargetxyz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waittargetxyz-uowaittargetxyzx-y-z--uowaittargetxyzanyanyany"></a>
#### `UO.WaitTargetXYZ(x, y, z)` — `UO.WaitTargetXYZ(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-cef153fea5fceef5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
