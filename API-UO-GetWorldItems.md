[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Повертає масив ID предметів світу чи обраного контейнера.

## Параметри

- `type` - Перший аргумент фільтрованої форми: graphic/type, -1 або 0xFFFF - будь-який. Це не serial. Без будь-яких аргументів використовується окрема форма без фільтрації.
- `color` - Hue; за замовчуванням -1, будь-який колір. 0xFFFF також допускає будь-який hue.
- `distance` — Радіус у клітинах X/Y. Негативне значення або відсутність використовують FindDistance; 0 означає ту ж клітину. Для контейнера перевіряється відстань до контейнера, чи не його внутрішні X/Y.
- `container` — За умовчанням земля. ground, числові 0/1 та їх рядки - земля. backpack, my та числовий -1 - прямий вміст рюкзака. Serial/hex-рядок/аліас контейнера - його прямий вміст; self вибирає предмети, чий батьківський персонаж. Невідоме ім'я та відсутній рюкзак дають порожній масив, не землю.
- `nearest` — За замовчуванням false. true сортує по відстані, потім по числовому serial. Для одного контейнера відстань у всіх результатів однакова.
- `maxZ` — Допустима різниця висот щодо self. Негативне значення або відсутність використовують FindVertical; 0 вимагає таку ж висоту. У контейнері береться висота контейнера.

## Повернене значення

Array<int> - serial/ID предметів, не type, координати або Amount. Порожній Array без збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без Ignore/дальності/висоти; GetWorldItems(type,...) використовує перелічені фільтри та Ignore. NPC/гравці не включаються до жодної форми.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Знімок FindItem/FindCount/GetFoundItems не змінюється. Команда не відкриває контейнер і не оминає вкладені сумки.
- Для вимкнення обмежень недостатньо -1: це вибір поточного налаштування, а не нескінченного радіусу. Вкажіть необхідну невід'ємну distance/maxZ або використовуйте форму без аргументів для всіх завантажених предметів землі.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Порахувати всі завантажені предмети землі – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: спеціальна форма без фільтрів.
- Результат не означає всі предмети картки чи сервера. Ignore тут не застосовується.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Знайти найближчу стопку потрібного типу та кольору – функція сценарію

**Параметри та порядок виконання:**

- type=0x0EED - золото, color=-1 - будь-який; distance=5, container=ground, nearest=true, maxZ=3.
- Перший запис — найближчий предмет, що не ігнорується; відстань не перевіряє стіни чи доступність перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Порахувати прямий вміст рюкзака - клас сценарію

**Параметри та порядок виконання:**

- Будь-які type/color; my вибирає рюкзак. Відстань 20 та перепад Z 255 відносяться до контейнера. false зберігає вихідний порядок.
- Вважаються прямі items, не одиниці в стосах і вміст вкладених сумок. Без рюкзака вертається порожній Array.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
