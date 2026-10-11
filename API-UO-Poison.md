[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Використовує досвід Poisoning, при необхідності на заданій меті.

## Параметри

- `target` — Необов'язковий serial/аліас цілі. Без аргументів - тільки UseSkill("Poisoning"). З аргументом - UseSkillAtTarget("Poisoning", target).

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Зареєстрована legacy-команда не є getter опору отрути або стану отруєння. Гілка викликає навичку та відкидає її 1/0.
- У формі з метою UseSkillAtTarget перевіряє позитивний serial, готує ціль до запиту навички; при неприйнятому навичці скасовує target. Отруєння цілі сервером не гарантується.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує досвід Poisoning, при необхідності на заданій меті.

```csharp
UO.Poison();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Зареєстрована legacy-команда не є getter опору отрути або стану отруєння. Гілка викликає навичку та відкидає її 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У формі з метою UseSkillAtTarget перевіряє позитивний serial, готує ціль до запиту навички; при неприйнятому навичці скасовує target. Отруєння цілі сервером не гарантується.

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
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
