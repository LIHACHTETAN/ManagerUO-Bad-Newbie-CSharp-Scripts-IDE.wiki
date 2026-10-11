[Українська](API-UO-RDblClick) · [Русский](RU-API-UO-RDblClick) · [English](EN-API-UO-RDblClick) · [Deutsch](DE-API-UO-RDblClick) · [Français](FR-API-UO-RDblClick) · [Italiano](IT-API-UO-RDblClick) · [Español](ES-API-UO-RDblClick) · [繁體中文](ZH-TW-API-UO-RDblClick) · [日本語](JA-API-UO-RDblClick) · [한국어](KO-API-UO-RDblClick)

# UO.RDblClick

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

Синтезирует двойное нажатие мыши: правая кнопка.

## Параметры

- `x` — int X в пикселях окна ClassicUO, не мировая координата.
- `y` — int Y в пикселях окна ClassicUO, не мировая координата.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.
- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Синтезирует двойное нажатие мыши: правая кнопка.

```csharp
UO.RDblClick(100, 100);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```
