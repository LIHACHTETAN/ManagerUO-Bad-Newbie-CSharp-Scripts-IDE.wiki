[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetProfile(object? arg0);
```

Читає публічний опис персонажа, який сервер надсилає вікна Profile. Корисно для читання нотаток або пошуку тексту в описі вибраного персонажа. Це не налаштування профілю менеджера.

## Параметри

- `serial` — serial персонажа: число, рядок з ID 0x… або селектор об’єкта, наприклад "self" чи "lasttarget". Це не тип тіла, не ім’я файлу й не профіль менеджера.

## Повернене значення

string - текст основного опису, без заголовка та підпису. Порожній опис є законним; порожній результат також можливий за відсутності відповіді за 3 секунди. Це не true/false. Запит надсилається при кожному виклику; якщо опис вже збережено в сеансі, він повертається відразу, включаючи чернетку відкритого вікна. Це не гарантія свіжої відповіді сервера.

## Поведінка

- Опис та його чернетка належать сеансу. Закриття вікна гри зберігає їх без публікації, відкриття відновлює вікно Profile. Явне закриття власного Profile відправляє змінений текст один раз; чужий текст не вирушає. Нова відповідь сервера замінює старі дані, розрив їх з'єднання очищає. GetProfile сам нічого не редагує.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- "self" - опис свого персонажа; не конфігурація облікового запису. Відображається текст, отриманий від сервера або вже збережений у сеансі.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Потрібен існуючий lasttarget. FindText шукає регістрозалежне слово "Healer" у довільному тексті. При збігу AddObject зберігає вибраний serial під ім'ям healerNote. Це нотатка користувача, не доказ професії NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Вся функція HasPublicNote наведена нижче. Перевіряє існування об'єкта та підрядок, повертає true/false. "Guild" - демонстраційний текст; пуста відповідь не підтверджує відсутність такого запису на сервері.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
