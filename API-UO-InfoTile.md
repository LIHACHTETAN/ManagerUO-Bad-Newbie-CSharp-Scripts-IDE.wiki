[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Показує інформацію про землю/статичний об'єкт поточної картки.

## Параметри

- `x` - Світова координата X. У формі з одним аргументом Y береться у персонажа.
- `y` — Світова координата Y. Два аргументи задають X/Y; параметрів Z або map цієї команди немає.

## Повернене значення

void - значення, що повертається немає. Результат не можна присвоїти як serial, graphic/type, кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

## Поведінка

- Інтерактивна команда без аргументів відкриває приціл для землі/статики; вибір предмета чи персонажа відхиляється. Вибраний тайл відображається у вікні та журналі.
- Звичайний скрипт без аргументів читає X/Y персонажа без прицілу. Координатні форми шукають саме землю (Land) зазначеної клітини: вони не вибирають статичний шар Z.
- У командному режимі знайдена земля з'являється також у вікні. У звичайному скрипті відомості виводяться до журналу. Для читання статичних записів масивом використовуйте GetStaticTileData/GetWorldCell.
- Карта має бути завантажена. За відсутності землі об'єкта, що повертається, немає — виводиться повідомлення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Земля під персонажем – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; у процедурі X/Y беруться у персонажа.
- Це виведення інформації, а не Array чи номер шару.

```csharp
UO.InfoTile();
```

### 2. Задана клітина – функція сценарію

**Параметри та порядок виконання:**

- x=1445, y=1690 — клітка поточної карти.
- Команда описує землю цієї клітини; для статичного об'єкта необхідний інтерактивний вибір чи API читання статик.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Сусідна клітина X — клас сценарію

**Параметри та порядок виконання:**

- Передано лише x; Y залишається координатою персонажа.
- Висота та map аргументами не задаються.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
