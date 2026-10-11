[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.

## Параметры

- `id` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `item` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `ObjID` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `amount` — В формах 2..4 — количество первым аргументом, затем item. 0 означает весь стек по правилам MoveItem; не меняйте порядок с формой Grab(item).
- `Count` — В формах 2..4 — количество первым аргументом, затем item. 0 означает весь стек по правилам MoveItem; не меняйте порядок с формой Grab(item).
- `container` — Только формы 3/4: явное назначение. Без него — state.ReceivingContainer, если >0, иначе backpack. Строки self/my/backpack в назначении означают рюкзак; ground — землю.
- `timeout` — Только форма 4, миллисекунды. Передаётся в CompactMoveItem с ожиданием подтверждения; координаты ground берутся из self, контейнера — 0xFFFF/0xFFFF/0.

## Возвращает

Числовой флаг int: 1 — интерактивный выбор принят, либо перенос принят/подтверждён согласно выбранной форме; 0 — неудача/нет подходящего предмета. Безаргументный результат не означает, что предмет уже перенесён.

## Поведение

- CompactGrab сохраняет историческую форму Grab(item)=1 единица. Формы без timeout используют CompactMoveItem без принудительного ожидания подтверждения; форма с timeout задаёт UO.Wait=true.
- Serial 0 сразу даёт 0. Неразрешённые/неподходящие объекты проверяются дальше путём MoveItem. Серверные правила, stack amount и текущий контейнер влияют на результат. Три/четыре аргумента не являются координатами drop.
- amount<=0 запрашивает весь стек. В форме с timeout отрицательная пауза становится 0, но выполняется минимум одна локальная проверка; между проверками UO.Wait(10). Частичный перенос подтверждается уменьшением исходного количества, полный — назначением и для ground X/Y/Z. Это наблюдение состояния мира, не свежий ответ протокола с ID запроса; уже подходящее состояние может дать 1 сразу. Timeout даёт 0, хотя запрос уже мог быть отправлен.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- CompactGrab сохраняет историческую форму Grab(item)=1 единица. Формы без timeout используют CompactMoveItem без принудительного ожидания подтверждения; форма с timeout задаёт UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Serial 0 сразу даёт 0. Неразрешённые/неподходящие объекты проверяются дальше путём MoveItem. Серверные правила, stack amount и текущий контейнер влияют на результат. Три/четыре аргумента не являются координатами drop.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
