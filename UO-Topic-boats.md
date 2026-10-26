[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Човни

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Керування рухом і зупинкою човна. Команда діє лише тоді, коли персонаж може керувати відповідним човном і сервер підтримує цю дію.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Рух човна | [UO.MoveBoat](UO-Topic-boats#uomoveboat-1) |
| Зупинка човна | [UO.StopBoat](UO-Topic-boats#uostopboat-1) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Керування човном

[UO.MoveBoat](UO-Topic-boats#uomoveboat-1) · [UO.StopBoat](UO-Topic-boats#uostopboat-1)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.MoveBoat

[Параметри, результат та всі сценарії](UO-Topic-boats#uomoveboat-1)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Параметри, результат та всі сценарії](UO-Topic-boats#uostopboat-1)

```csharp
UO.StopBoat();
```

## Повний опис команд

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uomoveboat-1) · [Русский](RU-UO-Topic-boats#uomoveboat-1) · [English](EN-UO-Topic-boats#uomoveboat-1) · [Deutsch](DE-UO-Topic-boats#uomoveboat-1) · [Français](FR-UO-Topic-boats#uomoveboat-1) · [Italiano](IT-UO-Topic-boats#uomoveboat-1) · [Español](ES-UO-Topic-boats#uomoveboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uomoveboat-1) · [日本語](JA-UO-Topic-boats#uomoveboat-1) · [한국어](KO-UO-Topic-boats#uomoveboat-1)

<a name="uo-moveboat-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Запитує напрямок та швидкість руху човна.

<a name="uo-moveboat-параметри"></a>
### Параметри

- `direction` - int, молодші 3 біта задають напрямок 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` — int, обмежується до 0..255 і наводиться до byte; 0 — запит на зупинку. Код протоколу, не швидкість клітинах/секунду.

<a name="uo-moveboat-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-moveboat-поведінка"></a>
### Поведінка

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.
- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

<a name="uo-moveboat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveboat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує напрямок та швидкість руху човна.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveboat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Параметри:** `direction` (Any), `speed` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uostopboat-1) · [Русский](RU-UO-Topic-boats#uostopboat-1) · [English](EN-UO-Topic-boats#uostopboat-1) · [Deutsch](DE-UO-Topic-boats#uostopboat-1) · [Français](FR-UO-Topic-boats#uostopboat-1) · [Italiano](IT-UO-Topic-boats#uostopboat-1) · [Español](ES-UO-Topic-boats#uostopboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uostopboat-1) · [日本語](JA-UO-Topic-boats#uostopboat-1) · [한국어](KO-UO-Topic-boats#uostopboat-1)

<a name="uo-stopboat-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.StopBoat();
```

Запитує зупинку руху човна.

<a name="uo-stopboat-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-stopboat-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-stopboat-поведінка"></a>
### Поведінка

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-stopboat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-stopboat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зупинку руху човна.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stopboat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
