[Українська](API-UO-ClearGumpsIgnore) · [Русский](RU-API-UO-ClearGumpsIgnore) · [English](EN-API-UO-ClearGumpsIgnore) · [Deutsch](DE-API-UO-ClearGumpsIgnore) · [Français](FR-API-UO-ClearGumpsIgnore) · [Italiano](IT-API-UO-ClearGumpsIgnore) · [Español](ES-API-UO-ClearGumpsIgnore) · [繁體中文](ZH-TW-API-UO-ClearGumpsIgnore) · [日本語](JA-API-UO-ClearGumpsIgnore) · [한국어](KO-API-UO-ClearGumpsIgnore)

# UO.ClearGumpsIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearGumpsIgnore();
```

Очищает оба набора игнорируемых gump ID и gump serial runtime.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Не закрывает окна. После очистки GetGumpInfo снова может вернуть снимок ранее игнорируемого gump.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Очищает оба набора игнорируемых gump ID и gump serial runtime.

```csharp
UO.ClearGumpsIgnore();
```

### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снять добавленное правило игнорирования.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```
