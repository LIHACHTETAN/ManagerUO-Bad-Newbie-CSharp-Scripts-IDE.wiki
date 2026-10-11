[Українська](API-UO-LoadHotkeys) · [Русский](RU-API-UO-LoadHotkeys) · [English](EN-API-UO-LoadHotkeys) · [Deutsch](DE-API-UO-LoadHotkeys) · [Français](FR-API-UO-LoadHotkeys) · [Italiano](IT-API-UO-LoadHotkeys) · [Español](ES-API-UO-LoadHotkeys) · [繁體中文](ZH-TW-API-UO-LoadHotkeys) · [日本語](JA-API-UO-LoadHotkeys) · [한국어](KO-API-UO-LoadHotkeys)

# UO.LoadHotkeys

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.LoadHotkeys();
```

Загружает сохранённые макросы и горячие клавиши.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Загружает сохранённые макросы и горячие клавиши.

```csharp
UO.LoadHotkeys();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```
