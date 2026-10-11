[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.StealthCnt();
```

Читает локальный счётчик смещения персонажа в скрытности.

## Параметры

Параметров нет.

## Возвращает

int — накопленная сумма max(abs(deltaX),abs(deltaY)) между вызовами при IsHidden. Это не гарантированное число серверных stealth-шагов и не оставшийся лимит.

## Поведение

- Без Player или когда Player не скрыт, сбрасывает count=0 и сохраняет текущие X/Y (либо -1). При скрытности сравнивает с предыдущими сохранёнными X/Y, прибавляет смещение и обновляет координаты.
- Счётчик изменяется при чтении. Перемещение туда и обратно между вызовами может быть пропущено; смена Z без X/Y не увеличивает счётчик.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает локальный счётчик смещения персонажа в скрытности.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Без Player или когда Player не скрыт, сбрасывает count=0 и сохраняет текущие X/Y (либо -1). При скрытности сравнивает с предыдущими сохранёнными X/Y, прибавляет смещение и обновляет координаты.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Счётчик изменяется при чтении. Перемещение туда и обратно между вызовами может быть пропущено; смена Z без X/Y не увеличивает счётчик.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
