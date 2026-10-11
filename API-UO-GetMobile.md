[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetMobile(object? arg0);
```

Збирає компактний запис властивостей по одному ID.

## Параметри

- `ID` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повернене значення

Array з 9 полів: [0] int serial, [1] string ім'я, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriety, [8] int напрям 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє, недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Наявність дев'яти полів не підтверджує існування персонажа; Використовуйте Exists. Команда сама не перевіряє, що ID належить саме Mobile. Для предмета можуть повернутися його ім'я/координати та нульові властивості персонажа.
- HP/MaxHP іншого персонажа залежать від надісланої сервером шкали. Z – висота, не шар екіпірування.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати ім'я та здоров'я свого персонажа — прямий скрипт

**Параметри та порядок виконання:**

- ID=self. [1] - ім'я, [5]/[6] - поточні та максимальні HP, а не Mana.
- Масив має фіксовані дев'ять полів. Порожнє ім'я та 0/0 можливі до входу у світ.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. Прочитати координати обраного персонажа – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на персонажа. [2]/[3]/[4] — X/Y/Z світу.
- Спочатку перевіряється наявність об'єкта. Якщо target – предмет у сумці, координати відносяться до його гампа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити стан вибраного класу Mobile - скрипт

**Параметри та порядок виконання:**

- [7] – значення notoriety, [8] – напрямок 0..7. Жодне поле не є type.
- Команда читає відомі дані, не спрямовує персонажа і не перемикає бойовий режим.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
