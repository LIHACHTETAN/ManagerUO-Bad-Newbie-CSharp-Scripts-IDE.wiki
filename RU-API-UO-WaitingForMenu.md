[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Ограниченно ждёт нужное количество появлений server menu.

## Параметры

- `delay` — int timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `delayValue` — int timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `menuCount` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `menuCountValue` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `blockMenu` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `blockMenuValue` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `menuName` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `menuNameValue` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `skillOrSerial` — Необязательный последний аргумент: TriggerWaitAction может сначала использовать навык по имени либо объект по serial. По умолчанию 0 — без действия.

## Возвращает

Числовой флаг int: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

## Поведение

- После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.
- Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками UO.Wait до 25 ms; заголовок проверяется Ordinal, не substring.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ограниченно ждёт нужное количество появлений server menu.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками UO.Wait до 25 ms; заголовок проверяется Ordinal, не substring.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
