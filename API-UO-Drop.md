[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Виконує повне перенесення зазначеного предмета за умовчанням на землю під персонажем.

## Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `ObjID` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. У короткій формі без count дорівнює 0.
- `Count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. У короткій формі без count дорівнює 0.
- `destination` — Тільки у формі з трьома аргументами: Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `X` — Тільки у формі із п'ятьма аргументами: світова X призначення на землі.
- `Y` - Світова Y для п'ятиаргументної форми.
- `Z` - Світова висота для п'ятиаргументної форми.

## Повернене значення

int 1 - запит повного перенесення прийнятий клієнтом; 0 - не вдалося. П'ятиаргументна сумісна форма має метадату object?, але фактично повертає int 1/0. Це не скидання раніше взятого DragItem: для нього використовуйте DropItem.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Зареєстровані форми з 1, 2, 3 та 5 аргументами. Форми із чотирма аргументами немає.
- Drop(item) переносить весь стек на землю під собою; Drop(item,count) задає одиниці; Drop(item,count,destination) дозволяє контейнер.
- Drop(item,count,X,Y,Z) завжди означає землю. Для контейнера з координатами гампа використовуйте MoveItem.
- Діють обмеження підйому, DropCheckCoord та перевірки сервера. Команда не чекає на окреме підтвердження доставки.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Весь стек під ноги – прямий скрипт

**Параметри та порядок виконання:**

- object=loot через AddObject, count=0 за замовчуванням.
- Призначення – поточна точка персонажа землі.

```csharp
var ok = UO.Drop("loot");
```

### 2. П'ять одиниць у рюкзак – функція сценарію

**Параметри та порядок виконання:**

- count=5 одиниць однієї стопки; destination=backpack.
- Третій аргумент тут є контейнер, не X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Явна точка на землі – клас сценарію

**Параметри та порядок виконання:**

- ObjID замініть своїм serial; Count=0 весь стек; X/Y/Z=1445/1690/0.
- Для цієї форми третє значення – X. Попередній Drag не потрібен.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
