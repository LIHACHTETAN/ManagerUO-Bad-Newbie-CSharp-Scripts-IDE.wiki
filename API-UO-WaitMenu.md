[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Реєструє три одноразові menu hooks.

## Параметри

- `prompt` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `MenuCaption` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt1` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt2` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt3` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `choice` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `ElementCaption` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice1` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice2` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice3` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.
- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.
- Для форм menu/choice менеджер вибирає перше меню, заголовок якого містить prompt без урахування регістру; SessionMenu вибирає перший пункт, ім'я якого містить choice так само без урахування регістру. Порожній текст підходить будь-кому; числовий текст - фрагмент імені, не індекс. Успішний вибір надсилає відповідь та закриває локальне меню. Одноразовий hook видаляється лише після успішного вибору, постійний залишається.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Реєструє три одноразові menu hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.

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
