[Українська](API-UO-SelectGump) · [Русский](RU-API-UO-SelectGump) · [English](EN-API-UO-SelectGump) · [Deutsch](DE-API-UO-SelectGump) · [Français](FR-API-UO-SelectGump) · [Italiano](IT-API-UO-SelectGump) · [Español](ES-API-UO-SelectGump) · [繁體中文](ZH-TW-API-UO-SelectGump) · [日本語](JA-API-UO-SelectGump) · [한국어](KO-API-UO-SelectGump)

# UO.SelectGump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SelectGump(object? arg0);
```

Выбирает существующий серверный gump для последующих обращений.

## Параметры

- `id` — int: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.
- `gumpId` — int: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.
- Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Выбирает существующий серверный gump для последующих обращений.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
