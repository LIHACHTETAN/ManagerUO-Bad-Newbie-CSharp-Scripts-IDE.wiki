[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Виводить локальний рядок у ігрове вікно та журнал із наближеним відображенням заданого оформлення. Корисно для помітних діагностичних повідомлень скрипта.

## Параметри

- `TextColor` — Колір тексту у форматі 0xRRGGBB, не UO hue. Альфа-канал не використовується. Приклад 0xFF8800 - помаранчевий; двигун вибирає найближчий колір з палітри UO.
- `BGColor` - Негативне число - фон за замовчуванням; невід'ємне - RGB 0xRRGGBB. Запрошений фон записується у виведення IDE, але окремий кольоровий прямокутник за рядком у вікні не малюється.
- `FontSize` — Запитаний розмір у пунктах: значення <= 0 замінюється на 10, потім застосовується діапазон 4..72. Ігровий номер шрифту обчислюється цілочислово як (розмір + 1) / 3; Точного настільного розміру у вікні гри немає.
- `FontName` — Назва шрифту для запису відомостей про оформлення у висновок IDE. Прогалини по краях видаляються; порожнє значення означає Consolas. Довільний Windows-шрифт у вікно гри ця команда не завантажує.

## Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

## Поведінка

- Усі п'ять аргументів обов'язкові: Text, TextColor, BGColor, ?FontSize?, ?FontName?. Текст видно локально, у IDE додатково зберігається запитане оформлення. Колір фону та ім'я шрифту є відомостями про оформлення, а не гарантією їх точного відтворення. ConColor не змінює явно переданий RGB.
- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.ClientPrintEx](API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx)

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.AddToSystemJournalEx - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Помаранчеве повідомлення, фон -1 за замовчуванням, розмір 12: виходить ігровий шрифт 4. Consolas зберігається у відомостях IDE. Колір може відрізнятися від точного RGB через палітру гри.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — функція сценарію

**Параметри та порядок виконання:**

- Позитивне значення BGColor 0x112233 зберігає запит фону в IDE. Для FontSize=0 використовується 10, порожній FontName стає Consolas. У ігровому вікні фон за цим параметром не забарвлюється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReportCount - повністю оголошена процедура. Вона повідомляє лише про зміну кількості, вибираючи зелений RGB при зростанні та червоний при зменшенні. Повертає нову кількість для наступного порівняння; результат належить ReportCount, а не AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
