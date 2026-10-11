[Українська](API-UO-ClientMarkChar) · [Русский](RU-API-UO-ClientMarkChar) · [English](EN-API-UO-ClientMarkChar) · [Deutsch](DE-API-UO-ClientMarkChar) · [Français](FR-API-UO-ClientMarkChar) · [Italiano](IT-API-UO-ClientMarkChar) · [Español](ES-API-UO-ClientMarkChar) · [繁體中文](ZH-TW-API-UO-ClientMarkChar) · [日本語](JA-API-UO-ClientMarkChar) · [한국어](KO-API-UO-ClientMarkChar)

# UO.ClientMarkChar

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

Обновляет клиентские метки LastTarget и/или LastAttack.

## Параметры

- `actionIndex` — int: 1 — LastTarget; 2 — LastAttack; 3 — обе. Другие значения печатают ошибку.
- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- ClientMarkChar изменяет сохранённые цели, не отправляя атаку и не отвечая на серверный target. Последующие команды могут использовать новую метку.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Обновить LastTarget — прямой скрипт

**Параметры и ход выполнения:**

- Сохранённой целью становится собственный персонаж.

```csharp
UO.ClientMarkChar(1,"self");
```

### 2. Обновить обе метки — функция сценария

**Параметры и ход выполнения:**

- Последняя цель используется для обеих клиентских меток.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Неверное действие — класс сценария

**Параметры и ход выполнения:**

- Ноль не входит в набор действий и приводит к сообщению об ошибке.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```
