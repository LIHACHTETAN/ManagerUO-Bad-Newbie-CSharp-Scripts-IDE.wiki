[Українська](API-UO-FillInfoWindow) · [Русский](RU-API-UO-FillInfoWindow) · [English](EN-API-UO-FillInfoWindow) · [Deutsch](DE-API-UO-FillInfoWindow) · [Français](FR-API-UO-FillInfoWindow) · [Italiano](IT-API-UO-FillInfoWindow) · [Español](ES-API-UO-FillInfoWindow) · [繁體中文](ZH-TW-API-UO-FillInfoWindow) · [日本語](JA-API-UO-FillInfoWindow) · [한국어](KO-API-UO-FillInfoWindow)

# UO.FillInfoWindow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.FillInfoWindow(object? arg0);
```

Добавляет одну строку в текстовое окно и показывает его.

## Параметры

- `S` — Текст строки; значение преобразуется в string.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Ранее накопленные строки сохраняются до ограничения MaxTextWindowLines.
- TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Показать строку — прямой скрипт

**Параметры и ход выполнения:**

- Текст передаётся в клиентское текстовое окно.

```csharp
UO.FillInfoWindow("Status ready");
```

### 2. Текст из переменной — функция сценария

**Параметры и ход выполнения:**

- Строка формируется из локального текущего HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

### 3. Две последовательные строки — класс сценария

**Параметры и ход выполнения:**

- Вторая команда добавляет second после first.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```
