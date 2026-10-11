[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.

## Параметри

- `TextEntryID` — int — точний ID елемент відповідного типу. Це не індекс, не GumpID та не serial вікна; 0 є звичайним ID, без підстановки першого елемента.
- `Value` - string - текст поля, включаючи порожній рядок для очищення. Обмеження довжини та допустимих символів самого поля зберігаються.

## Повернене значення

void - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.

## Поведінка

- Спочатку перевіряє існуючі вікна в поточному порядку інтерфейсу, а потім нові або оновлені серверні розмітки. Спрацьовує один раз на першому збігу типу та ID. Для конкретного вікна використовуйте NumGump* з індексом.
- Всі поля, що очікують, застосовуються до автоматичних відповідей кнопками. Повтор того ж типу та ID в одному скрипті замінює ще не виконане значення. Ліміт - 1024 очікують поля клієнта; перевищення викликає помилку скрипта.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.
- Обмежений полем текст може бути скорочено або відхилено; знайдений елемент все одно витрачає одноразову дію. Команда не надсилає відповідь кнопки і не чекає на сервер. Для перевірки використовуйте GetGumpInfo/NumGumpTextEntry.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Негайне заповнення – прямий скрипт

**Параметри та порядок виконання:**

- Перший параметр 33 - приклад ID потрібного елемента; замініть його реальним ID з InfoGump. Другий - значення, що встановлюється. Якщо елемента немає, дія залишається очікуваною.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. Заповнення до відкриття – функція сценарію

**Параметри та порядок виконання:**

- 33 - ID елемента, 100 - приклад ButtonID підтвердження, 0x40001234 - serial об'єкта, що відкриває форму. Замініть усі три значення своїми. Поле заповниться до відповіді, навіть якщо вікно надійшло пізніше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Заміна очікуваного значення – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики використовують ID 33. Якщо елемент не з'явився, діє останнє значення. Якщо вікно вже відкрито, обидві зміни виконуються одразу по порядку.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
