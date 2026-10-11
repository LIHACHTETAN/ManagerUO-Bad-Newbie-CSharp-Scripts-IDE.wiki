[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Обмежено чекає необхідну кількість появи server menu.

## Параметри

- `delay` — int timeout у мілісекундах, негативний стає 0. Навіть при 0 виконується одна перевірка.
- `delayValue` — int timeout у мілісекундах, негативний стає 0. Навіть при 0 виконується одна перевірка.
- `menuCount` — необов'язкова кількість появи, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `menuCountValue` — необов'язкова кількість появи, мінімум 1; за замовчуванням 1. Це не кількість пунктів меню.
- `blockMenu` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `blockMenuValue` — Необов'язкове ненульове число закриває menu, коли умова досягнута; 0 залишає його.
- `menuName` — необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `menuNameValue` — необов'язковий точний заголовок з урахуванням регістру; порожній допускає будь-хто.
- `skillOrSerial` — Необов'язковий останній аргумент: TriggerWaitAction може спочатку використовувати навичку на ім'я або об'єкт по serial. За замовчуванням 0 – без дії.

## Повернене значення

Числовий прапор int: 1 - помічені мінімум menuCount різних появ і останнє має потрібний заголовок; 0 - timeout. Існуюче меню може зараховуватися відразу.

## Поведінка

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity збільшує лічильник. Порожня identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.
- Кордон count перевіряється тільки за нової identity. При збігу та blockMenu закриває menu. Між перевірками UO.Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Обмежено чекає необхідну кількість появи server menu.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Після TriggerWaitAction читає GetLastMenuIdentity; нове identity збільшує лічильник. Порожня identity скидає пам'ять попереднього, тому те саме меню після закриття/перевідкриття може знову зарахуватися.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Кордон count перевіряється тільки за нової identity. При збігу та blockMenu закриває menu. Між перевірками UO.Wait до 25 ms; заголовок перевіряється Ordinal, не substring.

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
