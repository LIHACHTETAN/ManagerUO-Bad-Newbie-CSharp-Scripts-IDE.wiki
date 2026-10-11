[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.BandageSelf();
```

Ставит персонажа в качестве UO.Wait-target и использует на себе бинт типа `0x0E21`, выбранный из рюкзака. Операция отправляется клиентом и выполняется сервером асинхронно.

## Параметры

Параметров нет.

## Возвращает

`void`. Метод не возвращает статус лечения и не ждёт завершения бинтования.

## Поведение

- Runtime задаёт цель `Self`, затем ищет в рюкзаке ближайший подходящий предмет типа `0x0E21` с любым hue и использует его. Если бинт не найден, поиск сообщает об этом в системный журнал; результат поиска не возвращается вызывающему скрипту. Возможность и результат лечения зависят от серверного состояния персонажа.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Однократно использовать найденный в рюкзаке бинт на себе. — прямой скрипт

**Параметры и ход выполнения:**

- Однократно использовать найденный в рюкзаке бинт на себе.

```csharp
UO.BandageSelf();
```

### 2. Сначала проверить соединение, затем отправить действие; вызов не ждёт окончания лечения. — функция сценария

**Параметры и ход выполнения:**

- Сначала проверить соединение, затем отправить действие; вызов не ждёт окончания лечения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура только отправляет использование бинта и не сообщает об успехе лечения. — класс сценария

**Параметры и ход выполнения:**

- Процедура только отправляет использование бинта и не сообщает об успехе лечения.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
