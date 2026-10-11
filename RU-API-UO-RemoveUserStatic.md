[Українська](API-UO-RemoveUserStatic) · [Русский](RU-API-UO-RemoveUserStatic) · [English](EN-API-UO-RemoveUserStatic) · [Deutsch](DE-API-UO-RemoveUserStatic) · [Français](FR-API-UO-RemoveUserStatic) · [Italiano](IT-API-UO-RemoveUserStatic) · [Español](ES-API-UO-RemoveUserStatic) · [繁體中文](ZH-TW-API-UO-RemoveUserStatic) · [日本語](JA-API-UO-RemoveUserStatic) · [한국어](KO-API-UO-RemoveUserStatic)

# UO.RemoveUserStatic

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

Удаляет пользовательскую static-запись по ID.

## Параметры

- `ID` — int ID, возвращённый AddUserStatic; не graphic/type.

## Возвращает

Числовой флаг int: 1 — запись была и удалена, 0 — ID отсутствовал.

## Поведение

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.
- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет пользовательскую static-запись по ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
