[Українська](API-UO-GListSet) · [Русский](RU-API-UO-GListSet) · [English](EN-API-UO-GListSet) · [Deutsch](DE-API-UO-GListSet) · [Français](FR-API-UO-GListSet) · [Italiano](IT-API-UO-GListSet) · [Español](ES-API-UO-GListSet) · [繁體中文](ZH-TW-API-UO-GListSet) · [日本語](JA-API-UO-GListSet) · [한국어](KO-API-UO-GListSet)

# UO.GListSet

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.GListSet(object? arg0, object? arg1);
```

Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.

## Параметры

- `nameValue` — object? преобразуется в строку. Имена сравниваются без учёта регистра: "bandage" и "BANDAGE" — один ключ. Рекомендуется непустое строковое имя; пустое имя тоже допустимо.

## Возвращает

void — результата нет; отдельная команда, без присваивания.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. GListSet — 1 — прямой скрипт

**Параметры и ход выполнения:**

- bandage и gold — имена правил, числа — graphic. BANDAGE заменяет первую запись, не создаёт третью; вывод показывает порядок.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSet — 2 — функция сценария

**Параметры и ход выполнения:**

- processed начинается с 0. Три шага увеличивают сохранённый счётчик до 3; игровые предметы здесь не перемещаются.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

### 3. GListSet — 3 — класс сценария

**Параметры и ход выполнения:**

- mode — строка, limit — число 2. Режим выбирает ветку, число ограничивает обработку двумя шагами.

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
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
