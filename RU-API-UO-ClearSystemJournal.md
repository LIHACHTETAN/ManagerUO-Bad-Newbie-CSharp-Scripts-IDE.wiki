[Українська](API-UO-ClearSystemJournal) · [Русский](RU-API-UO-ClearSystemJournal) · [English](EN-API-UO-ClearSystemJournal) · [Deutsch](DE-API-UO-ClearSystemJournal) · [Français](FR-API-UO-ClearSystemJournal) · [Italiano](IT-API-UO-ClearSystemJournal) · [Español](ES-API-UO-ClearSystemJournal) · [繁體中文](ZH-TW-API-UO-ClearSystemJournal) · [日本語](JA-API-UO-ClearSystemJournal) · [한국어](KO-API-UO-ClearSystemJournal)

# UO.ClearSystemJournal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearSystemJournal();
```

Удаляет строки с именем автора System.

## Параметры

Параметров нет.

## Возвращает

void — нет возвращаемого значения. Не возвращает число удалённых строк. Счётчик совпадений и выбор текущего скрипта сбрасываются.

## Поведение

- Общий буфер доступен всем скриптам: удалённые строки перестают находиться. Снимки, ранее сохранённые другими скриптами, могут остаться, но их индекс станет -1.
- System распознаётся по имени автора без учёта регистра; это фильтр общего журнала ClassicUO.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Очистить выбранную область журнала — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. Удаляются только строки System.
- Счётчик последнего поиска становится 0; Print после очистки может добавить новую строку.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Очистить перед ожиданием — функция сценария

**Параметры и ход выполнения:**

- Очистка выполняется до сохранения временной метки. 1000 — ограниченное ожидание в миллисекундах.
- Для исключения старых сообщений обычно достаточно метки времени; очистка затрагивает и другие скрипты.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Проверить сброс выбранной записи — класс сценария

**Параметры и ход выполнения:**

- После очистки через текущий скрипт index=-1, даже если удалялась только часть буфера.
- Переменная text сохраняет ранее прочитанную копию, а GetFoundedText уже очищен.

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
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
