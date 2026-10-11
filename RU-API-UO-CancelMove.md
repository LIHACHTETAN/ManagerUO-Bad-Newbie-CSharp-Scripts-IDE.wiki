[Українська](API-UO-CancelMove) · [Русский](RU-API-UO-CancelMove) · [English](EN-API-UO-CancelMove) · [Deutsch](DE-API-UO-CancelMove) · [Français](FR-API-UO-CancelMove) · [Italiano](IT-API-UO-CancelMove) · [Español](ES-API-UO-CancelMove) · [繁體中文](ZH-TW-API-UO-CancelMove) · [日本語](JA-API-UO-CancelMove) · [한국어](KO-API-UO-CancelMove)

# UO.CancelMove

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.CancelMove();
```

Отключает разрешение дальнейшего движения скриптом через MoveOff.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Вызывает MoveOff, который переводит runtime/менеджер в состояние MoveEnabled=false. Чтобы снова разрешить движение, нужен MoveOn. Команда не откатывает уже отправленные шаги.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Запретить движение — прямой скрипт

**Параметры и ход выполнения:**

- Следующие команды движения учитывают выключенное разрешение.

```csharp
UO.CancelMove();
```

### 2. Снова разрешить движение — функция сценария

**Параметры и ход выполнения:**

- MoveOn явно восстанавливает разрешение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

### 3. Защитная остановка при отсутствии соединения — класс сценария

**Параметры и ход выполнения:**

- Отключённое соединение используется как условие для запрета последующих шагов.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
