[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Ищет сообщение в локальном журнале и сохраняет найденную запись с её полями.

## Параметры

- `pattern` — Искомая подстрока или несколько альтернатив через |, например success|failed. Пробелы по краям каждой альтернативы удаляются, пустые альтернативы пропускаются. Это обычный текст, не регулярное выражение. Используйте непустой шаблон.
- `Convert.ToString` — Искомая подстрока или несколько альтернатив через |, например success|failed. Пробелы по краям каждой альтернативы удаляются, пустые альтернативы пропускаются. Это обычный текст, не регулярное выражение. Используйте непустой шаблон.
- `maxLinesOrIgnoreCase` — Только форма из двух аргументов: -1 — весь доступный журнал без учёта регистра; 0 — не проверять ни одной строки; положительное число — проверить не более этого числа последних строк с учётом регистра. Другие отрицательные значения ограничиваются 0.
- `serial` — Третий и последующие аргументы включают расширенную форму. Второй аргумент этой формы — числовой serial автора сообщения, не graphic/type. -1 отключает фильтр; 0 выбирает serial=0. Hex-строка с числом также преобразуется в число; имя алиаса объекта здесь не разрешается.
- `color` — Третий аргумент расширенной формы — числовой UO hue; -1 или 0xFFFF отключают фильтр. 0 выбирает hue=0. Это не RGB.
- `startTime` — Необязательная начальная метка Now(), int в миллисекундах. При заданном положительном endTime значение startTime=0 означает начало выполнения. Если обе метки отсутствуют/неположительные, фильтра времени нет.
- `endTime` — Необязательная конечная метка Now(), int в миллисекундах. Отсутствует или 0 — текущее время. Порядок положительных границ несущественен. Будущая метка ограничивается текущим временем.
- `newestOnly` — Необязательный bool, по умолчанию false. true прекращает поиск после первого совпадения; LineCount тогда 0 или 1. false подсчитывает все подходящие строки, выбирая всё равно самую новую.
- `caseSensitive` — Необязательный bool расширенной формы, по умолчанию false. true учитывает регистр. Форма только с pattern, напротив, всегда учитывает регистр.

## Возвращает
int: 0 — подходящей строки нет; положительное число — позиция самой новой подходящей записи, считая от конца всего журнала, начиная с 1. Это не число совпадений и не номер альтернативы шаблона. Для нулевого индекса используйте LineIndex/GetFoundedTextIndex, для количества совпадений — LineCount, для номера альтернативы — GetFoundedTextID. Последующие новые сообщения могут изменить индекс, но сохранённые поля выбранной записи остаются доступны.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Поиск не ожидает нового текста. Пустой шаблон в текущем InJournal подходит любой строке, но не задаёт ID альтернативы; для проверки наличия строк используйте HighJournal/LowJournal.
- Форма из двух аргументов задаёт лимит/регистр, а не serial. Для serial обязательно передать также color. Одноаргументный SetJournalLine может ограничить область поиска.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() предоставляет host текущего выполнения: это целое число миллисекунд тех же native-часов, которые использует журнал. Не заменяйте его Environment.TickCount, Unix-временем или собственным Stopwatch: начало отсчёта будет другим. В обычной программе .cs/.csproj вызывайте context.Now() у переданного CSharpScriptGlobals.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить сообщение с учётом регистра — прямой скрипт

**Параметры и ход выполнения:**

- pattern=You see — подстрока, регистр важен. found=0 означает отсутствие.
- Текст копируется из найденной записи; приход нового сообщения не заменяет его.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Несколько исходов без учёта регистра — функция сценария

**Параметры и ход выполнения:**

- Второй аргумент -1 снимает лимит строк и отключает учёт регистра.
- outcome=0 для success, 1 для failed; это номер альтернативы, не ID говорящего.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Проверить только двадцать последних строк — класс сценария

**Параметры и ход выполнения:**

- 20 — максимум проверяемых строк, регистр важен. matches — количество подходящих строк в проверенной области.
- found содержит позицию плюс 1, а не matches. Запись диагностического текста тоже может пополнить журнал.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Все расширенные параметры — прямой скрипт

**Параметры и ход выполнения:**

- serial=0x00001234 — пример автора, color=0x0044 — hue. Замените реальными значениями. started/endTime — миллисекундные метки.
- true останавливает поиск на первой строке; false не учитывает регистр. Ожидание 350 мс отдельно, InJournal сам не ждёт.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Фильтр только по времени — функция сценария

**Параметры и ход выполнения:**

- serial=-1 и color=-1 отключают оба фильтра. Две метки ограничивают время.
- newestOnly и caseSensitive опущены: false и false. Без совпадения возвращается 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
