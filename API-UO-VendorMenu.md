[Українська](API-UO-VendorMenu) · [Русский](RU-API-UO-VendorMenu) · [English](EN-API-UO-VendorMenu) · [Deutsch](DE-API-UO-VendorMenu) · [Français](FR-API-UO-VendorMenu) · [Italiano](IT-API-UO-VendorMenu) · [Español](ES-API-UO-VendorMenu) · [繁體中文](ZH-TW-API-UO-VendorMenu) · [日本語](JA-API-UO-VendorMenu) · [한국어](KO-API-UO-VendorMenu)

# UO.VendorMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.VendorMenu(object? arg0);
void UO.VendorMenu(object? arg0, object? arg1);
```

Використовує продавця або реєструє постійне menu hook.

## Параметри

- `vendor` — Форма з одним аргументом: serial/аліас об'єкта продавця.
- `menu` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.
- `choice` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.
- Не здійснює купівлю або продаж автоматично. Відкриття та вибір меню визначаються сервером; зареєстрований hook діє на наступні відповідні меню до скасування.
- Для форм menu/choice менеджер вибирає перше меню, заголовок якого містить prompt без урахування регістру; SessionMenu вибирає перший пункт, ім'я якого містить choice так само без урахування регістру. Порожній текст підходить будь-кому; числовий текст - фрагмент імені, не індекс. Успішний вибір надсилає відповідь та закриває локальне меню. Одноразовий hook видаляється лише після успішного вибору, постійний залишається.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує продавця або реєструє постійне menu hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не здійснює купівлю або продаж автоматично. Відкриття та вибір меню визначаються сервером; зареєстрований hook діє на наступні відповідні меню до скасування.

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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```
