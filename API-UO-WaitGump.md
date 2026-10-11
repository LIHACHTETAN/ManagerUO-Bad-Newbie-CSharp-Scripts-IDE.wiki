[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Реєструє послідовність одноразових відповідей кнопки. Скрипт продовжує роботу одразу; відсутність вікна не викликає 30-секундну затримку.

## Параметри

- `triggerId` - int ButtonID або числова string. Один рядок може містити послідовність через | або кому. Форми з 2..16 аргументами набувають послідовності; в них також допустимі масиви та вкладені послідовності. Усі ID розбираються до реєстрації. Порожня послідовність, більше 256 очікуваних кнопок клієнта або вкладеність більше 32 рівнів викликають помилку без часткової реєстрації.
- `Value` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger1` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger2` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger3` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger4` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger5` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger6` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger7` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger8` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger9` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger10` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger11` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger12` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger13` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger14` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger15` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.
- `trigger16` - Елемент послідовності: int ButtonID, числова string, рядок з | / комою або Array таких елементів. Порядок – зліва направо. Застосовуються загальні межі та правила triggerId. Value - ім'я єдиного параметра форми object?, що також приймає масив.

## Повернене значення

void - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.

## Поведінка

- Шукає реальну кнопку Activate із потрібним ButtonID; кнопки перемикання сторінки та вікна без потрібної кнопки пропускаються. Наступні ID не оминають перший чекаючий. На одну доставку розмітки не більше однієї відповіді в одне вікно. Оновлена ​​розмітка може використовувати той самий об'єкт вікна.
- Наступний WaitGump того самого скрипта доповнює його послідовність очікування. Пошук не обмежений GumpID: для точного вибору використовуйте NumGumpButton або SendGumpSelect. ButtonID=0 спрацює лише за наявності кнопки Activate з ID 0; це не універсальний спосіб закриття.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Одна відповідь – прямий скрипт

**Параметри та порядок виконання:**

- 100 — ButtonID відповіді. WaitGump реєструє його перед UseObject; подальше виконання не означає, що сервер вже прийняв відповідь.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. Кілька кроків – функція сценарію

**Параметри та порядок виконання:**

- 7, 22 та 1 — ButtonID послідовних форм. Ці ID перевіряються по порядку. Число аргументів не задає затримку; дзвінок реєструє всю послідовність.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Скасування очікувань – клас сценарію

**Параметри та порядок виконання:**

- Рядок 7|22|1 задає ту саму послідовність. TerminateAll потім очищає всі дії гампів, що очікують, і зупиняє всі процедури; це глобальна дія.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```
