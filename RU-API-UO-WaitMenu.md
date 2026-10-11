[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Регистрирует до трёх одноразовых menu hooks.

## Параметры

- `prompt` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `MenuCaption` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt1` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt2` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `prompt3` — Строка шаблона заголовка server menu. Пары передаются в порядке заголовок, элемент.
- `choice` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `ElementCaption` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice1` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice2` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.
- `choice3` — Строка выбора элемента для соответствующего заголовка. Не ID кнопки обычного gump.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Каждая пара передаётся _manager.AddMenuHook(prompt, choice, false). Зарегистрированные формы — 2/4/6 аргументов. false обозначает одноразовый hook; AutoMenu/двухаргументный VendorMenu используют постоянный hook.
- Не блокирует скрипт до появления меню. Hook расходуется менеджером при подходящем меню; результат выполнения сервером не возвращается. Для наличия меню используйте WaitingMenu, для hooks — MenuHookPresent.
- Для форм menu/choice менеджер выбирает первое меню, заголовок которого содержит prompt без учёта регистра; SessionMenu выбирает первый пункт, имя которого содержит choice так же без учёта регистра. Пустой текст подходит любому; числовой текст — фрагмент имени, не индекс. Успешный выбор отправляет ответ и закрывает локальное меню. Одноразовый hook удаляется только после успешного выбора, постоянный остаётся.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Регистрирует до трёх одноразовых menu hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Каждая пара передаётся _manager.AddMenuHook(prompt, choice, false). Зарегистрированные формы — 2/4/6 аргументов. false обозначает одноразовый hook; AutoMenu/двухаргументный VendorMenu используют постоянный hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не блокирует скрипт до появления меню. Hook расходуется менеджером при подходящем меню; результат выполнения сервером не возвращается. Для наличия меню используйте WaitingMenu, для hooks — MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
