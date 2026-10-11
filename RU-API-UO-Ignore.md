[Українська](API-UO-Ignore) · [Русский](RU-API-UO-Ignore) · [English](EN-API-UO-Ignore) · [Deutsch](DE-API-UO-Ignore) · [Français](FR-API-UO-Ignore) · [Italiano](IT-API-UO-Ignore) · [Español](ES-API-UO-Ignore) · [繁體中文](ZH-TW-API-UO-Ignore) · [日本語](JA-API-UO-Ignore) · [한국어](KO-API-UO-Ignore)

# UO.Ignore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Добавляет или удаляет serial в обычном списке игнорирования поиска.

## Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `stateValue` — Необязательный режим. Число 0 выключает, ненулевое включает. Строки "off", "false" (без учёта регистра) и ровно "0" выключают; любая другая строка включает. Без аргумента режима — добавить.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Ignore(id) вызывает bridge.Ignore(serial), добавляющий serial в State.IgnoredSerials. Ignore(id,stateValue) выбирает Ignore либо Unignore. Нельзя считать любую непустую строку истинной: перечисленные выключающие слова обрабатываются отдельно.
- Это фильтр поиска, не скрытие и не удаление объекта. Именованные фильтры типов AddIgnoreList хранятся отдельно.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Добавляет или удаляет serial в обычном списке игнорирования поиска.

```csharp
UO.Ignore("lasttarget");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Ignore(id) вызывает bridge.Ignore(serial), добавляющий serial в State.IgnoredSerials. Ignore(id,stateValue) выбирает Ignore либо Unignore. Нельзя считать любую непустую строку истинной: перечисленные выключающие слова обрабатываются отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это фильтр поиска, не скрытие и не удаление объекта. Именованные фильтры типов AddIgnoreList хранятся отдельно.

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
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
