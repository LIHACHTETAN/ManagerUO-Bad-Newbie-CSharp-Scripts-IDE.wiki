[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Читает или меняет настройку постоянного бега текущего профиля ClassicUO.

## Параметры

- `enabled` — `0` отключает постоянный бег; любое ненулевое значение включает его.

## Возвращает

Форма без аргументов возвращает `1`, если настройка включена, иначе `0`. Форма с аргументом возвращает `null`.

## Поведение

- Значение читается из текущего профиля. Установка изменяет `AlwaysRun` и сохраняет текущий профиль. Без активного профиля getter возвращает `0`, а setter сообщает об ошибке в клиентский журнал и не меняет настройку.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать настройку; 1 означает, что постоянный бег включён. — прямой скрипт

**Параметры и ход выполнения:**

- Прочитать настройку; 1 означает, что постоянный бег включён.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Включить постоянный бег и сохранить настройку текущего профиля. — функция сценария

**Параметры и ход выполнения:**

- Включить постоянный бег и сохранить настройку текущего профиля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Отключить постоянный бег, только если он сейчас включён. — класс сценария

**Параметры и ход выполнения:**

- Отключить постоянный бег, только если он сейчас включён.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
