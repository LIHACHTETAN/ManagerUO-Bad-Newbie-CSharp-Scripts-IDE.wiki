[Українська](API-UO-GetUserStatics) · [Русский](RU-API-UO-GetUserStatics) · [English](EN-API-UO-GetUserStatics) · [Deutsch](DE-API-UO-GetUserStatics) · [Français](FR-API-UO-GetUserStatics) · [Italiano](IT-API-UO-GetUserStatics) · [Español](ES-API-UO-GetUserStatics) · [繁體中文](ZH-TW-API-UO-GetUserStatics) · [日本語](JA-API-UO-GetUserStatics) · [한국어](KO-API-UO-GetUserStatics)

# UO.GetUserStatics

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetUserStatics();
```

Читает state.UserStatics.

## Параметры

Параметров нет.

## Возвращает

Array строк [id, serializedText], отсортированных по id. Каждый id — int, serializedText — string; пустой словарь даёт пустой массив.

## Поведение

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает state.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
