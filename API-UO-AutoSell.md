[Українська](API-UO-AutoSell) · [Русский](RU-API-UO-AutoSell) · [English](EN-API-UO-AutoSell) · [Deutsch](DE-API-UO-AutoSell) · [Français](FR-API-UO-AutoSell) · [Italiano](IT-API-UO-AutoSell) · [Español](ES-API-UO-AutoSell) · [繁體中文](ZH-TW-API-UO-AutoSell) · [日本語](JA-API-UO-AutoSell) · [한국어](KO-API-UO-AutoSell)

# UO.AutoSell

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AutoSell(object? arg0, object? arg1, object? arg2);
```

Створює, оновлює або видаляє правило автоматичного продажу переважно списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

## Параметри

- `ItemType` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `ItemColor` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. Обов'язковий.
- `Quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». Обов’язковий параметр.

## Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

## Поведінка

- Усі 3 аргументів є обов'язковими. Це налаштування правила, не функція очікування.
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](API-UO-AutoBuyEx) додає фільтри ціни/імені при купівлі; [ClearShopList](API-UO-ClearShopList) скидає обидві автоматизації повністю.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дозволити продаж одного кинджала – прямий скрипт

**Параметри та порядок виконання:**

- 0x0F51 - graphic кинджала, будь-який hue, 1 - одиниця за одну пропозицію. Команда не вибирає конкретний serial та не перевіряє корисність/цінність речі. Виберіть точний type/color свого товару.

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

### 2. Продавати лише робу певного забарвлення – функція сценарію

**Параметри та порядок виконання:**

- 0x1F03 - приклад стандартного graphic роби, 0x0044 - приклад hue. Замініть обидва на свій товар. 5 - одиниці, не ціна; параметри мінімальної ціни та імені Sell/AutoSell не приймають. Сервер повинен включити річ у пропозицію продажу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. Вимкнути продаж двох типів перед походом до NPC — клас сценарію

**Параметри та порядок виконання:**

- Ім'я процедури довільне; itemType та hue - її параметри. Інші правила, покупка та іменовані списки користувачів зберігаються. Якщо інший включений список також продає ці предмети, вимкніть відповідне правило у ньому через налаштування.

## Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```
