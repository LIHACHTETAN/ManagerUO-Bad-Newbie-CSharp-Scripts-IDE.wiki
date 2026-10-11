[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Morph(object? arg0);
```

Локально змінює graphic поточного персонажа.

## Параметри

- `type` - int body graphic або рядок type, що дозволяється ResolveType. 0 відновлює graphic, збережений у першому Morph; Ненульове число наводиться до ushort.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.Morph без Player нічого не змінює. Під час першого виклику зберігає _originalGraphic, потім надає Player.Graphic. Runtime оновлює ticksAnim=Timer, навіть якщо Player відсутній.
- Це локальний зовнішній вигляд, не серверна трансформація й не зміна раси/доступних навичок. Значення за межами ushort не перевіряються цією функцією bridge і приводяться до 16 бітів.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Локально змінює graphic поточного персонажа.

```csharp
UO.Morph("0x0190");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.Morph без Player нічого не змінює. Під час першого виклику зберігає _originalGraphic, потім надає Player.Graphic. Runtime оновлює ticksAnim=Timer, навіть якщо Player відсутній.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це локальний зовнішній вигляд, не серверна трансформація й не зміна раси/доступних навичок. Значення за межами ushort не перевіряються цією функцією bridge і приводяться до 16 бітів.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
