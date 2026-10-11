[Українська](API-UO-EasyObject) · [Русский](RU-API-UO-EasyObject) · [English](EN-API-UO-EasyObject) · [Deutsch](DE-API-UO-EasyObject) · [Français](FR-API-UO-EasyObject) · [Italiano](IT-API-UO-EasyObject) · [Español](ES-API-UO-EasyObject) · [繁體中文](ZH-TW-API-UO-EasyObject) · [日本語](JA-API-UO-EasyObject) · [한국어](KO-API-UO-EasyObject)

# UO.EasyObject

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Сохраняет имя объекта без интерактивного запроса target.

## Параметры

- `name` — Имя записи runtime Objects, преобразуемое в string.
- `object` — Необязательный serial/ссылка. Без него сохраняется GetLastObject.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Сохранить последний объект — прямой скрипт

**Параметры и ход выполнения:**

- Имя получает текущий LastObject.

```csharp
UO.EasyObject("last-used");
```

### 2. Сохранить себя — функция сценария

**Параметры и ход выполнения:**

- Двухаргументная форма сохраняет переданный serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

### 3. Удалить временную запись — класс сценария

**Параметры и ход выполнения:**

- Forget удаляет только сохранённую связь имени.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```
