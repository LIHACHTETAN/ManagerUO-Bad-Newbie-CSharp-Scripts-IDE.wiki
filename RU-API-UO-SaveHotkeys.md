[Українська](API-UO-SaveHotkeys) · [Русский](RU-API-UO-SaveHotkeys) · [English](EN-API-UO-SaveHotkeys) · [Deutsch](DE-API-UO-SaveHotkeys) · [Français](FR-API-UO-SaveHotkeys) · [Italiano](IT-API-UO-SaveHotkeys) · [Español](ES-API-UO-SaveHotkeys) · [繁體中文](ZH-TW-API-UO-SaveHotkeys) · [日本語](JA-API-UO-SaveHotkeys) · [한국어](KO-API-UO-SaveHotkeys)

# UO.SaveHotkeys

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SaveHotkeys();
```

Сохраняет макросы и горячие клавиши.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SaveHotkeys вызывает _world.Macros.Save через Invoke. Сохраняется локальная таблица макросов текущего профиля.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет макросы и горячие клавиши.

```csharp
UO.SaveHotkeys();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- SaveHotkeys вызывает _world.Macros.Save через Invoke. Сохраняется локальная таблица макросов текущего профиля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```
