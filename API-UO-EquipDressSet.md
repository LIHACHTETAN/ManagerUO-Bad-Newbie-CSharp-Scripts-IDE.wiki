[Українська](API-UO-EquipDressSet) · [Русский](RU-API-UO-EquipDressSet) · [English](EN-API-UO-EquipDressSet) · [Deutsch](DE-API-UO-EquipDressSet) · [Français](FR-API-UO-EquipDressSet) · [Italiano](IT-API-UO-EquipDressSet) · [Español](ES-API-UO-EquipDressSet) · [繁體中文](ZH-TW-API-UO-EquipDressSet) · [日本語](JA-API-UO-EquipDressSet) · [한국어](KO-API-UO-EquipDressSet)

# UO.EquipDressSet

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.EquipDressSet();
```

Альтернативне ім'я DressSavedSet: відновлює той самий безіменний набір одягу.

## Параметри

Параметрів немає.

## Повернене значення

Практично Числовий прапор int: 1 (умова виконано) - всі необхідні запити локально прийняті або необхідні шари вже збіглися; 0 (умова не виконана) - набору немає, з'єднання немає або хоча б один запит відхилено. Зареєструватись object? допускає цей int. Це не ID, не кількість одягнених речей і не підтвердження сервера.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- Точний збіг поточного та збереженого ID пропускається без повторного use/підняття. Зникла річ не замінюється схожим type. Помилка однієї операції не скасовує успішні та не заважає спробам інших; автоматичного відкату немає. Потрібні з'єднання та завантажені речі. Під час зняття використовується справжній рюкзак.
- UO.Set("equipfordress", 0) вибирає запит використання предмета (початковий режим); ненульове значення – pickup/equip. Потрібний wearable-шар перевіряється в обох режимах. Вже одягнена річ не перемикається повторним використанням. DressSpeed діє після прийнятого запиту, зняття додатково дотримується DropDelay.
- Dress і Arm мають тип результату null навіть у разі відмови. Повідомлення про прийняття запитів не означає підтвердження сервером. Якщо продовження залежить від надягання, перевіряйте фактичні шари з обмеженим очікуванням.
- [UO.SetDress](API-UO-SetDress) · [UO.Dress](API-UO-Dress) · [UO.DressSavedSet](API-UO-DressSavedSet) · [UO.SetArm](API-UO-SetArm) · [UO.Arm](API-UO-Arm) · [UO.DressSpeed](API-UO-DressSpeed)

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Потрібний набір повинен бути збережений раніше у тому ж стані runtime. Не викликайте SetDress/SetArm безпосередньо перед кожним відновленням: це перепише ціль поточними речами.

```csharp
return UO.EquipDressSet();
```

### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Ненульовий equipfordress вибирає pickup/equip; 350 - мілісекунди DressSpeed. Ці настройки залишаються в runtime після прикладу. Зняття та надягання вирішує сервер.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- lasttarget — ID речі, яка повинна входити до заздалегідь збереженого набору. Контрольний шар 3 означає взуття, 1 - Праву руку. AwaitSlot робить до 20 перевірок з паузою 100 мс і не повторює команду. Це підтверджує лише вибрану річ не весь набір.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
