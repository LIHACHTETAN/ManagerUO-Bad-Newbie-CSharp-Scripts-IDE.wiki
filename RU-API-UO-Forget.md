[Українська](API-UO-Forget) · [Русский](RU-API-UO-Forget) · [English](EN-API-UO-Forget) · [Deutsch](DE-API-UO-Forget) · [Français](FR-API-UO-Forget) · [Italiano](IT-API-UO-Forget) · [Español](ES-API-UO-Forget) · [繁體中文](ZH-TW-API-UO-Forget) · [日本語](JA-API-UO-Forget) · [한국어](KO-API-UO-Forget)

# UO.Forget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Forget(object? arg0);
```

Без сообщения удаляет сохранённое имя из runtime Objects.

## Параметры

- `name` — Имя записи, преобразуемое в string.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Ветка вызывает state.Objects.Remove. В отличие от DeleteObject, эта форма не печатает подтверждение и не сообщает об отсутствующем имени. Объект игрового мира не удаляется.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Удалить временное имя — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только связь имени с serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

### 2. Отсутствующее имя — функция сценария

**Параметры и ход выполнения:**

- Отсутствующее имя допускается без сообщения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

### 3. Имя из переменной — класс сценария

**Параметры и ход выполнения:**

- Удаление относится к точной строке name.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```
