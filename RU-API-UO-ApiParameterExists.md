[Українська](API-UO-ApiParameterExists) · [Русский](RU-API-UO-ApiParameterExists) · [English](EN-API-UO-ApiParameterExists) · [Deutsch](DE-API-UO-ApiParameterExists) · [Français](FR-API-UO-ApiParameterExists) · [Italiano](IT-API-UO-ApiParameterExists) · [Español](ES-API-UO-ApiParameterExists) · [繁體中文](ZH-TW-API-UO-ApiParameterExists) · [日本語](JA-API-UO-ApiParameterExists) · [한국어](KO-API-UO-ApiParameterExists)

# UO.ApiParameterExists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.ApiParameterExists(object? arg0);
```

Проверяет регистрацию значения runtime или именованного объекта.

## Параметры

- `name` — Обязательная string: точное зарегистрированное имя, не выражение вызова. Регистр и пробелы по краям не важны; UO. автоматически не добавляется. Пустое или неизвестное имя даёт 0. Пользовательские процедуры не учитываются.

## Возвращает

int 1, если регистрация существует, иначе 0. Допустимы сравнения с true/false либо 1/0. Результат не подтверждает существование игрового объекта, успех действия или разрешение сервера.

## Поведение

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.ApiParameterExists — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первый пример проверяет игровое имя с явным UO. и возвращает 1. Точное проверяемое имя и количество аргументов, когда оно требуется, видны в вызове.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

### 2. UO.ApiParameterExists — 2 — функция сценария

**Параметры и ход выполнения:**

- Второй пример проверяет C# либо сохранённый селектор аргумента. Int(value) существует, Int() — нет; backpack является селектором. Скрипт возвращает 1 либо "1:0" согласно показанным вызовам.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

### 3. UO.ApiParameterExists — 3 — класс сценария

**Параметры и ход выполнения:**

- Третий пример содержит полную вспомогательную функцию. Он сравнивает удалённую короткую форму или неподдерживаемую арность с доступной формой. Параметры name, first, second и count передают имена/количество без изменений. Результат — 0 для проверок вызова и "0:1" для проверки значений.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```
