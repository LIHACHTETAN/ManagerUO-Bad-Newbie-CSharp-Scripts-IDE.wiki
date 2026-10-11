[Українська](API-UO-TextPrint) · [Русский](RU-API-UO-TextPrint) · [English](EN-API-UO-TextPrint) · [Deutsch](DE-API-UO-TextPrint) · [Français](FR-API-UO-TextPrint) · [Italiano](IT-API-UO-TextPrint) · [Español](ES-API-UO-TextPrint) · [繁體中文](ZH-TW-API-UO-TextPrint) · [日本語](JA-API-UO-TextPrint) · [한국어](KO-API-UO-TextPrint)

# UO.TextPrint

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.TextPrint(object? arg0);
```

Добавляет строку в локальное текстовое окно и открывает его.

## Параметры

- `text` — Текст через ToString; сохраняется как передан.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- При лимите MaxTextWindowLines=2000 удаляет старые строки, затем добавляет text или пустую строку, задаёт _textWindowOpen=true и показывает окно. Это не UO.Print в журнал и не речь серверу.
- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Добавляет строку в локальное текстовое окно и открывает его.

```csharp
UO.TextPrint("Example");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- При лимите MaxTextWindowLines=2000 удаляет старые строки, затем добавляет text или пустую строку, задаёт _textWindowOpen=true и показывает окно. Это не UO.Print в журнал и не речь серверу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```
