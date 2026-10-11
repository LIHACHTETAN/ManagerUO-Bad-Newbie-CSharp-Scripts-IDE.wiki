[Українська](API-UO-TargetToTile) · [Русский](RU-API-UO-TargetToTile) · [English](EN-API-UO-TargetToTile) · [Deutsch](DE-API-UO-TargetToTile) · [Français](FR-API-UO-TargetToTile) · [Italiano](IT-API-UO-TargetToTile) · [Español](ES-API-UO-TargetToTile) · [繁體中文](ZH-TW-API-UO-TargetToTile) · [日本語](JA-API-UO-TargetToTile) · [한국어](KO-API-UO-TargetToTile)

# UO.TargetToTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.TargetToTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Негайно відповідає вже активний серверний приціл координатами тайла.

## Параметри

- `Tile` — Graphic/type тайла, 0..65535, не serial. Нуль позначає координатну мету без зазначеної графіки.
- `X` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `Y` — Світова координата Y на поточній карті, 0..65535.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `Z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

## Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

## Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Ціль з graphic=0 вимагає координатного прицілу; предметний приціл не сприймає землю.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Відповісти на відкритий приціл – прямий скрипт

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

### 2. Спочатку дочекатися прицілу – функція сценарію

**Параметри та порядок виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Перевірити відсутність відкладеної відповіді – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```
