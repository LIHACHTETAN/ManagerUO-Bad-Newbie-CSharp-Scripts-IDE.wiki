[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Регистрирует постоянный menu hook: при появлении серверного меню с подходящей подписью клиент выбирает подходящий пункт. Вызов не открывает меню и не ждёт его синхронно.

## Параметры

- `prompt` — подстрока заголовка серверного меню.
- `choice` — подстрока подписи пункта меню.

## Возвращает

`void`. Вызов только регистрирует hook и не сообщает, найдено ли меню или успешно ли выбран пункт.

## Поведение

- При каждом обновлении клиента hook ищет ещё не закрытое серверное меню, заголовок которого содержит `prompt`. Если найден пункт, подпись которого содержит `choice`, клиент выбирает его. Hook остаётся зарегистрированным после выбора, поэтому сработает и на последующих подходящих меню. Удалить hooks можно через `UO.CancelMenu()`.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Ожидать меню с заголовком "Choose material" и выбирать пункт с текстом "Copper". — прямой скрипт

**Параметры и ход выполнения:**

- Ожидать меню с заголовком "Choose material" и выбирать пункт с текстом "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Подстроки сравниваются без учёта регистра; hook действует и на последующие совпавшие меню. — функция сценария

**Параметры и ход выполнения:**

- Подстроки сравниваются без учёта регистра; hook действует и на последующие совпавшие меню.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Зарегистрировать hook на время этой задачи, затем удалить все hooks этого клиента. — класс сценария

**Параметры и ход выполнения:**

- Зарегистрировать hook на время этой задачи, затем удалить все hooks этого клиента.
- Другие действия скрипта могут выполняться до появления меню.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
