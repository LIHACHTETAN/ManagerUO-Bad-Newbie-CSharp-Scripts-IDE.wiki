[Українська](API-UO-SetDefault) · [Русский](RU-API-UO-SetDefault) · [English](EN-API-UO-SetDefault) · [Deutsch](DE-API-UO-SetDefault) · [Français](FR-API-UO-SetDefault) · [Italiano](IT-API-UO-SetDefault) · [Español](ES-API-UO-SetDefault) · [繁體中文](ZH-TW-API-UO-SetDefault) · [日本語](JA-API-UO-SetDefault) · [한국어](KO-API-UO-SetDefault)

# UO.SetDefault

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetDefault(object? arg0, object? arg1);
```

Сохраняет именованный alias serial в состоянии runtime.

## Параметры

- `name` — Имя alias как текст, регистр обрабатывает Objects-словарь.
- `object` — Serial/алиас через Arg/GetObject. Имя и serial идут в этом порядке.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.
- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет именованный alias serial в состоянии runtime.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
