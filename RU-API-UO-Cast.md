[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Cast(object? arg0);
```

Запрашивает применение заклинания по названию. Ровно один параметр: spellName, например UO.Cast("Heal"). Цель выбирается отдельно: мышкой появившимся прицелом либо через WaitTargetObject перед Cast. Принятие запроса не подтверждает успешный эффект.

## Параметры

- `spellName` — Обязательная строка — английское название заклинания в кавычках: "Heal", "Cure", "Greater Heal". Имена не переводятся вместе с интерфейсом. Словарь также распознаёт встроенные алиасы и слова заклинаний. Числовой ID, включая строку "29", target, расстояние, notoriety, maxZ и ожидание не являются параметрами Cast. [Все имена и школы](RU-Spell-Catalog).

## Возвращает

int: 1/true — клиент принял запрос; 0/false — название не распознано либо запрос локально отклонён. Можно писать if UO.Cast("Heal") { ... } либо сравнивать с 1/true. Это не ID заклинания и не подтверждение лечения/урона. Отсутствующий или лишний аргумент вызывает ошибку. Прицел и завершение заклинания команда не ожидает.

## Поведение

- Единственная форма: UO.Cast(spellName). Второго и следующих аргументов нет. Поиск цели, подготовка ответа, ожидание и очистка выполняются отдельными командами.
- Для ручного выбора очистите свою прежнюю очередь CancelWaitTarget, вызовите Cast и щёлкните нужный объект прицелом. Сам Cast очередь не очищает: сценарий мог подготовить её заранее.
- Для автоматической цели сначала вызовите WaitTargetObject(serial/алиас), затем Cast(name). Такой порядок позволяет ответить на быстрый прицел сервера. Для заклинаний без прицела ответ не подготавливайте.
- Сервер определяет доступность заклинания, ресурсы, допустимую цель, дальность и эффект. Положительный результат подтверждает только локальное принятие запроса.
- Подготовленная очередь может остаться при отказе сервера без прицела. Удалите её CancelWaitTarget после ограниченного ожидания или локального отказа. Не запускайте параллельно другие сценарии с target.
- Принятый запрос обновляет TicksSpell. Cast не ждёт анимацию, лечение или изменение HP. Каталожный ID объясняет внутренний протокол, но не заменяет название в аргументе.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Cure: выбрать цель мышкой — прямой скрипт

**Параметры и ход выполнения:**

- Cure — единственный аргумент Cast. После запуска выберите персонажа игровым прицелом. Серверный отказ и результат проверяйте в игре.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Heal: отдельная цель на себя — функция сценария

**Параметры и ход выполнения:**

- self — аргумент WaitTargetObject; Heal — единственный аргумент Cast. 3000 — три секунды для прицела в этом примере, не гарантия завершения лечения. Finally удаляет оставшийся ответ и при отказе.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная функция для выбранного союзника — класс сценария

**Параметры и ход выполнения:**

- spellName, target, cleanupDelayMs — параметры вашей функции CastAtObject, не перегрузка UO.Cast. Внутри Cast принимает только spellName. ASC переводит строковый ID в число; 4000 — задержка очистки очереди. true означает принятие запроса, не успех лечения.

## Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
