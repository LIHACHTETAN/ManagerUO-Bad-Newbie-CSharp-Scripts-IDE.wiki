[Українська](API-UO-GListClear) · [Русский](RU-API-UO-GListClear) · [English](EN-API-UO-GListClear) · [Deutsch](DE-API-UO-GListClear) · [Français](FR-API-UO-GListClear) · [Italiano](IT-API-UO-GListClear) · [Español](ES-API-UO-GListClear) · [繁體中文](ZH-TW-API-UO-GListClear) · [日本語](JA-API-UO-GListClear) · [한국어](KO-API-UO-GListClear)

# UO.GListClear

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.GListClear();
```

Очищает весь временный список перед новой серией действий.

## Параметры

Параметров нет.

## Возвращает

void — результата нет. После очистки GListSize() возвращает 0.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. GListClear — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Clear удаляет оба правила, Size подтверждает пустоту. Предметы персонажа остаются на месте.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListClear — 2 — функция сценария

**Параметры и ход выполнения:**

- Старые правила удаляются перед добавлением ore; перебор показывает только новое правило с graphic 0x19B9.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListClear — 3 — класс сценария

**Параметры и ход выполнения:**

- Число, ранее прочитанное в retained, остаётся доступным после очистки списка. Список уже содержит 0 записей.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```
