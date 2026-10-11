[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Печатает диагностический снимок известного клиенту объекта.

## Параметры

- `object` — Необязательный serial/ссылка. Без аргумента используется bridge.LastTarget.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Сообщение содержит serial как 0xXXXXXXXX, имя, graphic/type, hue и X/Y/Z. Поля читаются из локальной модели; отсутствующий объект даёт пустое имя и нулевые поля. Команда не запрашивает свежие server properties.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Снимок последней цели — прямой скрипт

**Параметры и ход выполнения:**

- Отсутствующий аргумент означает LastTarget.

```csharp
UO.Dump();
```

### 2. Снимок себя — функция сценария

**Параметры и ход выполнения:**

- Все поля относятся к собственному персонажу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3. Снимок проверенного объекта — класс сценария

**Параметры и ход выполнения:**

- Проверка Exists отделяет отсутствующую модель от объекта с нулевыми полями.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
