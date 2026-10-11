[Українська](API-UO-OpenDoor) · [Русский](RU-API-UO-OpenDoor) · [English](EN-API-UO-OpenDoor) · [Deutsch](DE-API-UO-OpenDoor) · [Français](FR-API-UO-OpenDoor) · [Italiano](IT-API-UO-OpenDoor) · [Español](ES-API-UO-OpenDoor) · [繁體中文](ZH-TW-API-UO-OpenDoor) · [日本語](JA-API-UO-OpenDoor) · [한국어](KO-API-UO-OpenDoor)

# UO.OpenDoor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.OpenDoor();
```

Запрашивает открывание двери перед персонажем.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- OpenDoor вызывает GameActions.OpenDoor через Invoke. Serial двери не принимается; поиск и правила открытия принадлежат GameActions/серверу.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает открывание двери перед персонажем.

```csharp
UO.OpenDoor();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- OpenDoor вызывает GameActions.OpenDoor через Invoke. Serial двери не принимается; поиск и правила открытия принадлежат GameActions/серверу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```
