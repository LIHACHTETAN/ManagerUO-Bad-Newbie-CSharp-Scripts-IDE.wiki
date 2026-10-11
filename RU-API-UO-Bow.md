[Українська](API-UO-Bow) · [Русский](RU-API-UO-Bow) · [English](EN-API-UO-Bow) · [Deutsch](DE-API-UO-Bow) · [Français](FR-API-UO-Bow) · [Italiano](IT-API-UO-Bow) · [Español](ES-API-UO-Bow) · [繁體中文](ZH-TW-API-UO-Bow) · [日本語](JA-API-UO-Bow) · [한국어](KO-API-UO-Bow)

# UO.Bow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Bow();
```

Отправляет действие персонажа bow через GameActions.EmoteAction.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Это анимация/действие персонажа. Команда не возвращает подтверждение сервера и не ждёт окончания анимации.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Поклон — прямой скрипт

**Параметры и ход выполнения:**

- Отправить один поклон.

```csharp
UO.Bow();
```

### 2. Поклон при соединении — функция сценария

**Параметры и ход выполнения:**

- Проверка соединения предшествует отправке действия.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура приветствия — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленная процедура отправляет то же действие.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```
