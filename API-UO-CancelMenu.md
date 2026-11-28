[Українська](API-UO-CancelMenu) · [Русский](RU-API-UO-CancelMenu) · [English](EN-API-UO-CancelMenu) · [Deutsch](DE-API-UO-CancelMenu) · [Français](FR-API-UO-CancelMenu) · [Italiano](IT-API-UO-CancelMenu) · [Español](ES-API-UO-CancelMenu) · [繁體中文](ZH-TW-API-UO-CancelMenu) · [日本語](JA-API-UO-CancelMenu) · [한국어](KO-API-UO-CancelMenu)

# UO.CancelMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.CancelMenu();
```

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Викликає ClearMenuHooks менеджера. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього служить CloseMenu.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

### 1. Зняти всі hooks - прямий скрипт

**Параметри та порядок виконання:**

- Видалення відноситься до всього набору menu hooks клієнта.

```csharp
UO.CancelMenu();
```

### 2. Обмежити дію AutoMenu - функція сценарію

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

### 3. Зупинити автоматичний вибір та закрити меню – клас сценарію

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
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

### `UO.CancelMenu()` — `UO.CancelMenu()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-6b8a413e6e01e9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
