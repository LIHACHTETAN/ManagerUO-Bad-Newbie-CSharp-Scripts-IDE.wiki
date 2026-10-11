[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Перевіряє, чи сервер про активний стан обраної здатності/заклинання. Корисна перед повторною активацією здатності, що підтримується. Сама нічого не включає, не кастує та не вибирає мету.

## Параметри

- `SpellName` — Єдиний обов'язковий параметр: англійське ім'я з каталогу заклинань або цілий ID. Наприклад, "Confidence" і 402 позначають одне заклинання Bushido. Регістр не важливий, підкреслення імені замінюються пробілами. Числовий рядок також розпізнається. Не передавайте ID персонажа, type предмета чи номер навички.

## Повернене значення

int: 1 — сервер повідомив активний стан цього ID; 0 — такого активного стану зараз немає. У C# перевіряйте числовий результат: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Це логічний ознака, а чи не кількість, час чи результат останнього каста. Невідоме ім'я, ID поза 1…65535 і відсутність отриманого стану теж дають 0.

## Поведінка

- Список оновлює пакет сервера 0xBF/0x25: увімкнення додає ID, вимкнення прибирає. Працює без графічного вікна та без кнопки заклинання на екрані. Закриття вікна зберігає стан; розрив з'єднання очищує його. Відповідь 0 не доводить, що персонаж не здатний використовувати заклинання. Сервер має надсилати цей статус; це універсальна перевірка всіх баффів. Для миттєвих Heal/Recall такий приклад не підтверджує успішного касту. Тривалість, мана, доступність і успіх заклинання цією командою, що залишилася, не визначаються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірка стану за ID — прямий скрипт

**Параметри та порядок виконання:**

- 402 — ID Confidence. Змінна active містить 1 або 0; true тут еквівалентний 1. Повідомлення описує набутий статус, не результат спроби каста.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Не повторювати активну здатність – функція сценарію

**Параметри та порядок виконання:**

- "Confidence" - той же ID 402. Cast приймає лише назву. Запит надсилається один раз, якщо активного статусу немає; він не гарантує успіху на сервері. Не запускайте цей фрагмент у швидкому циклі: відповідь сервера може запізнюватися.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Очікування підтвердження з межею – клас сценарію

**Параметри та порядок виконання:**

- spell - назва або ID; expected - true для включення, false для вимкнення; timeoutMs — межа очікування в мілісекундах. Main чекає до '500' мс з перевірками кожні '25' мс і нічого не кастує. Функція повертає true під час збігу, інакше false. Це обмежене очікування локального стану, що не доказ причини його зміни; фактичний час може збільшитись при паузі скрипту або навантаженні.

## Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
