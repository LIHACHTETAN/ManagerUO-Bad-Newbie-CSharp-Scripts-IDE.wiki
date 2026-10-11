[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.UseSkill(object? arg0);
```

Просит сервер применить навык по названию. Ровно один параметр: skillName. UO.UseSkill("Hiding") пытается скрыть собственного персонажа. Если навыку нужна цель, выберите её игровым прицелом или заранее отдельной командой WaitTargetObject.

## Параметры

- `skillName` — Обязательная строка — точное английское имя навыка, например "Hiding", "Anatomy" или "Meditation". Регистр не важен; пробелы и подчёркивания автоматически не исправляются. Номер навыка, serial, self, расстояние, notoriety, maxZ и ожидание сюда не передаются. [Все имена](RU-Skill-Catalog).

## Возвращает

int: 1/true — клиент принял запрос; 0/false — неизвестное имя либо локальный отказ. Это не успешный результат навыка, рост навыка или признак скрытности. Для скрытности читайте Hidden(). Можно писать if UO.UseSkill("Hiding") { ... } либо сравнивать с 1/true. Отсутствующий или лишний аргумент — ошибка вызова.

## Поведение

- Единственная форма: UO.UseSkill(skillName). Второго и последующих параметров нет. Поиск, цель и ожидание выполняются другими командами.
- Hiding и Meditation не требуют выбора другого объекта. Не готовьте для них WaitTargetObject: оставшаяся очередь может ответить следующему постороннему прицелу.
- Anatomy использует прицел. Вызовите UseSkill("Anatomy") и выберите персонажа мышкой. Для автоматического ответа сначала выполните WaitTargetObject, затем UseSkill: так не пропустите быстрый ответ сервера.
- UseSkill не создаёт и не очищает очередь target. Если вы подготовили ответ, очистите его CancelWaitTarget при отказе/тайм-ауте. Другие сценарии с прицелом одновременно не запускайте.
- Poisoning, Provocation и другие многошаговые навыки требуют отдельной обработки дополнительных целей/инструментов. Один заранее выбранный объект не завершает любой навык.
- Название в словаре не гарантирует применение без инструмента. Для добычи нужен инструмент; заклинания вызываются Cast. Правила и успешность определяет сервер.
- Принятый запрос обновляет TicksSkill. Команда не ждёт скрытность, эффект, повышение навыка или расходование очереди.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Скрыться через Hiding — прямой скрипт

**Параметры и ход выполнения:**

- Hiding — единственный аргумент. UO.Wait(1000) даёт время для ответа; Hidden читает полученный флаг. Возврат 1 у UseSkill ещё не означает, что вы скрылись.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomy с отдельно подготовленной целью — функция сценария

**Параметры и ход выполнения:**

- Anatomy — единственный параметр UseSkill; mobile относится к WaitTargetObject. ASC переводит hex-строку GetSerial в число для проверки диапазона. 1500 — миллисекунды ожидания в примере. Finally убирает оставшуюся очередь; результат Anatomy смотрите в игре.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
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
```

### 3. Meditation и наблюдение за маной — класс сценария

**Параметры и ход выполнения:**

- Meditation вызывается без цели. before хранит прежнюю ману, 2000 — период наблюдения. Рост маны может иметь другие причины; это не доказательство медитации и не обещание фиксированной скорости восстановления.

## Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
