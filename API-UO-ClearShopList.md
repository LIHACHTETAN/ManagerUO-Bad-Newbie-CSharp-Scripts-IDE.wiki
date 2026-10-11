[Українська](API-UO-ClearShopList) · [Русский](RU-API-UO-ClearShopList) · [English](EN-API-UO-ClearShopList) · [Deutsch](DE-API-UO-ClearShopList) · [Français](FR-API-UO-ClearShopList) · [Italiano](IT-API-UO-ClearShopList) · [Español](ES-API-UO-ClearShopList) · [繁體中文](ZH-TW-API-UO-ClearShopList) · [日本語](JA-API-UO-ClearShopList) · [한국어](KO-API-UO-ClearShopList)

# UO.ClearShopList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearShopList();
```

Видаляє правила автоматичної купівлі та продажу активного профілю.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Очищає BackNewbieAutoBuyRules та BackNewbieAutoSellRules, вимикає загальні AutoBuy/AutoSell, оновлює OptionsGump та зберігає профіль. Список місяця не змінюється; відсутність профілю дає пусту дію.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє правила автоматичної купівлі та продажу активного профілю.

```csharp
UO.ClearShopList();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Видалити правило купівлі бинтів разом із іншими правилами торгівлі.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

## Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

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
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```
