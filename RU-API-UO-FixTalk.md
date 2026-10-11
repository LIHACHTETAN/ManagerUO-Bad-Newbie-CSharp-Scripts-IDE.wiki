[Українська](API-UO-FixTalk) · [Русский](RU-API-UO-FixTalk) · [English](EN-API-UO-FixTalk) · [Deutsch](DE-API-UO-FixTalk) · [Français](FR-API-UO-FixTalk) · [Italiano](IT-API-UO-FixTalk) · [Español](ES-API-UO-FixTalk) · [繁體中文](ZH-TW-API-UO-FixTalk) · [日本語](JA-API-UO-FixTalk) · [한국어](KO-API-UO-FixTalk)

# UO.FixTalk

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.FixTalk();
```

Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Ветка ExecuteLegacyManualAlias только вызывает SystemMessage. Она не исправляет движение, речь, контейнеры или сетевой протокол.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Уведомление о совместимости — прямой скрипт

**Параметры и ход выполнения:**

- Сообщение описывает отсутствие необходимости в старом патче.

```csharp
UO.FixTalk();
```

### 2. Вызов в процедуре — функция сценария

**Параметры и ход выполнения:**

- Процедура совместимости не изменяет игровой мир.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

### 3. Продолжение скрипта — класс сценария

**Параметры и ход выполнения:**

- После диагностического сообщения выполнение продолжается.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```
