[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Disconnect();
```

Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Якщо автоматичний reconnect вимкнений, BeginScriptControlledDisconnect зберігає виконуючий виклик worker для наступного UO.Connect. Менеджерська сесія отримує RequestDisconnect.
- Самостійний клієнт викликає Socket.Disconnect та PrepareForReconnect. При увімкненому глобальному reconnect явно планує збережений перехід сцени. У LoginScene очищає popup та повертає Main.
- Повернення void не повідомляє результату перепідключення. Стан з'єднання читається окремо; Налаштування автоматичного reconnect можуть ініціювати новий вхід.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

### 1. Вимкнути сесію - прямий скрипт

**Параметри та порядок виконання:**

- Команда скасовує і активний, і транспорт, що встановлюється.

```csharp
UO.Disconnect();
```

### 2. Явне повторне підключення – функція сценарію

**Параметри та порядок виконання:**

- При вимкненому AR зухвалий worker може сам дійти до Connect.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Вимкнути лише сполучену сесію – клас сценарію

**Параметри та порядок виконання:**

- Умова використовує локальний прапор поточної сесії.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

### `UO.Disconnect()` — `UO.Disconnect()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
