[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Ставить очікувану об'єктну мету і відправляє заклинання на ім'я або числове ID.

## Параметри

- `SpellName` - string з ім'ям заклинання, у тому числі underscore замість пробілу, або числовий ID для bridge.Cast.
- `ObjID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повернене значення

int/логічний результат 1 - клієнт прийняв запит Cast; 0 — запит відхилено. Успіх заклинання сервером не підтверджується.

## Поведінка

- Рядкова форма йде через CastAtTarget; числова форма ставить WaitTargetObject, потім bridge.Cast. При відмові Cast скасовується очікувана мета. При прийнятті оновлюється ticksSpell.
- Bridge відхиляє непозитивний spellId, відсутність з'єднання та мертвого персонажа. Таймер відзначає відправлення, а чи не закінчення кастування; Результат впливу об'єкт залежить від сервера.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Лікувати себе – прямий скрипт

**Параметри та порядок виконання:**

- Heal ставить self метою наступного серверного курсору.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. Числовий ID - функція сценарію

**Параметри та порядок виконання:**

- Числова форма передає ID 4 клієнту; 1 означає надсилання запиту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Перевірити вибраний об'єкт — клас сценарію

**Параметри та порядок виконання:**

- Локальна перевірка існування допомагає не використовувати відсутній lasttarget.

## Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
