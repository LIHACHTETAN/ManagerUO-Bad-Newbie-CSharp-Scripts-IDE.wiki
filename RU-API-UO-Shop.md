[Українська](API-UO-Shop) · [Русский](RU-API-UO-Shop) · [English](EN-API-UO-Shop) · [Deutsch](DE-API-UO-Shop) · [Français](FR-API-UO-Shop) · [Italiano](IT-API-UO-Shop) · [Español](ES-API-UO-Shop) · [繁體中文](ZH-TW-API-UO-Shop) · [日本語](JA-API-UO-Shop) · [한국어](KO-API-UO-Shop)

# UO.Shop

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Shop();
```

Печатает локальный список торговых строк.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias читает bridge.GetShopList и соединяет строки через " | " для SystemMessage. Меню продавца не открывается, покупка/продажа не выполняется.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает локальный список торговых строк.

```csharp
UO.Shop();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias читает bridge.GetShopList и соединяет строки через " | " для SystemMessage. Меню продавца не открывается, покупка/продажа не выполняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```
