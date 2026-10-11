[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.

## Параметры

- `gumpId` — Необязательный int/числовое значение. Резолвер сначала ищет совпавший server/local serial, затем индекс серверного gump. Без аргумента передаётся -1 и выбирается последний gump.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Аргумент с именем gumpId не гарантирует поиск только по ID. CloseGumpUnsafe для серверного gump отправляет кнопку 0, затем удаляет локальное окно. Если gump не найден, действие отсутствует. Это не CancelMenu и не очистка ожидающего WaitGump.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Закрыть последний gump — прямой скрипт

**Параметры и ход выполнения:**

- Форма без аргумента выбирает последний доступный серверный gump.

```csharp
UO.CancelGump();
```

### 2. Закрыть gump по известному ID — функция сценария

**Параметры и ход выполнения:**

- Используется фактический ID первого gump; список может измениться между вызовами.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Явный последний индекс — класс сценария

**Параметры и ход выполнения:**

- Значение -1 явно выбирает последний gump в резолвере.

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
        UO.CancelGump(-1);
        return null;
    }
}
```
