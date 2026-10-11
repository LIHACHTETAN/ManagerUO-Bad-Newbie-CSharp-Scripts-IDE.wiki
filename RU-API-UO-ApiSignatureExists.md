[Українська](API-UO-ApiSignatureExists) · [Русский](RU-API-UO-ApiSignatureExists) · [English](EN-API-UO-ApiSignatureExists) · [Deutsch](DE-API-UO-ApiSignatureExists) · [Français](FR-API-UO-ApiSignatureExists) · [Italiano](IT-API-UO-ApiSignatureExists) · [Español](ES-API-UO-ApiSignatureExists) · [繁體中文](ZH-TW-API-UO-ApiSignatureExists) · [日本語](JA-API-UO-ApiSignatureExists) · [한국어](KO-API-UO-ApiSignatureExists)

# UO.ApiSignatureExists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Проверяет регистрацию имени с заданным числом аргументов.

## Параметры

- `name` — Обязательная string: точное зарегистрированное имя, не выражение вызова. Регистр и пробелы по краям не важны; UO. автоматически не добавляется. Пустое или неизвестное имя даёт 0. Пользовательские процедуры не учитываются.
- `argumentCount` — Обязательный int: полное количество позиционных аргументов, включая явно переданные необязательные. Отрицательное или неподдерживаемое количество даёт 0. Типы самих аргументов не проверяются.

## Возвращает

int 1, если регистрация существует, иначе 0. Допустимы сравнения с true/false либо 1/0. Результат не подтверждает существование игрового объекта, успех действия или разрешение сервера.

## Поведение

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.ApiSignatureExists — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первый пример проверяет игровое имя с явным UO. и возвращает 1. Точное проверяемое имя и количество аргументов, когда оно требуется, видны в вызове.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

### 2. UO.ApiSignatureExists — 2 — функция сценария

**Параметры и ход выполнения:**

- Второй пример проверяет C# либо сохранённый селектор аргумента. Int(value) существует, Int() — нет; backpack является селектором. Скрипт возвращает 1 либо "1:0" согласно показанным вызовам.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("Int", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("Int", 0));
    return null;
}
```

### 3. UO.ApiSignatureExists — 3 — класс сценария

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```
