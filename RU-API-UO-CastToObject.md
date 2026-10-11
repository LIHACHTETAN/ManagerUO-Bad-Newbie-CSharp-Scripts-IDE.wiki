[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.

## Параметры

- `SpellName` — string с именем заклинания, в том числе underscore вместо пробела, либо числовой ID для bridge.Cast.
- `ObjID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

int/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех заклинания сервером не подтверждается.

## Поведение

- Строковая форма идёт через CastAtTarget; числовая форма ставит WaitTargetObject, затем bridge.Cast. При отказе Cast отменяется ожидающая цель. При принятии обновляется ticksSpell.
- Bridge отклоняет неположительный spellId, отсутствие соединения и мёртвого персонажа. Таймер отмечает отправку, а не окончание кастования; результат воздействия на объект зависит от сервера.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Лечить себя — прямой скрипт

**Параметры и ход выполнения:**

- Heal ставит self целью следующего серверного курсора.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. Числовой ID — функция сценария

**Параметры и ход выполнения:**

- Числовая форма передаёт ID 4 клиенту; 1 означает отправку запроса.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Проверить выбранный объект — класс сценария

**Параметры и ход выполнения:**

- Локальная проверка существования помогает не использовать отсутствующий lasttarget.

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
