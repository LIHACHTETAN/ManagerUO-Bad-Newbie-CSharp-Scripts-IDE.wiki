[Українська](API-UO-UserStaticExists) · [Русский](RU-API-UO-UserStaticExists) · [English](EN-API-UO-UserStaticExists) · [Deutsch](DE-API-UO-UserStaticExists) · [Français](FR-API-UO-UserStaticExists) · [Italiano](IT-API-UO-UserStaticExists) · [Español](ES-API-UO-UserStaticExists) · [繁體中文](ZH-TW-API-UO-UserStaticExists) · [日本語](JA-API-UO-UserStaticExists) · [한국어](KO-API-UO-UserStaticExists)

# UO.UserStaticExists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.UserStaticExists(object? arg0);
```

Проверяет наличие ID в пользовательских static-записях.

## Параметры

- `id` — int ID AddUserStatic; не graphic/type и не serial.

## Возвращает

Числовой флаг int: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

## Поведение

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет наличие ID в пользовательских static-записях.

```csharp
UO.Print(UO.UserStaticExists(1));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
