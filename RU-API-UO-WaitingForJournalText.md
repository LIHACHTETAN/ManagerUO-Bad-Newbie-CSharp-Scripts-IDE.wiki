[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase, object? skillNameOrObjectId);
```

Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.

## Параметры

- `startTime` — Обязательная метка Now(), int миллисекунд от начала runtime. Проверяются строки с меткой не меньше startTime; 0 включает записи с нулевой меткой.
- `maxDelay` — Обязательный максимум ожидания в миллисекундах. 0 и отрицательные значения означают один немедленный проход, а не бесконечное ожидание.
- `text` — Искомая подстрока или несколько альтернатив через |, например success|failed. Пробелы по краям каждой альтернативы удаляются, пустые альтернативы пропускаются. Это обычный текст, не регулярное выражение. Используйте непустой шаблон.
- `equals` — Необязательный int: 0 (по умолчанию) — подстрока; ненулевое значение — весь текст должен совпасть с одной альтернативой.
- `ignoreCase` — Необязательный int: 0 (по умолчанию) — учитывать регистр; ненулевое — не учитывать.
- `skillNameOrObjectId` — Необязательный навык по имени, serial/hex-строка или разрешаемый алиас объекта. Сначала распознаётся название навыка, иначе используется объект. 0/пустая строка отключают действие. Навык/предмет запускается один раз перед поиском.

## Возвращает

void — возвращаемого значения нет, не присваивайте вызов переменной. После завершения GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для bool результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.WaitingForJournalText");
UO.WaitingForJournalText(Now(), 2000, "notice");
```

### 1. Ожидать одну подстроку — прямой скрипт

**Параметры и ход выполнения:**

- startTime — метка до ожидания; maxDelay=2000 мс; сравнение подстроки с учётом регистра.
- Команда не возвращает true/false: проверяется выбранная запись.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Точное совпадение без регистра — функция сценария

**Параметры и ход выполнения:**

- startTime=0; maxDelay=0 — один проход. equals=1 — весь текст, ignoreCase=1 — без регистра.
- Выводится номер альтернативы 0 или 1; длинная строка с дополнительными словами не подойдёт.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Запустить навык и ожидать результат — класс сценария

**Параметры и ход выполнения:**

- Шестой аргумент Hiding запускает навык один раз. equals=0 — подстрока, ignoreCase=1 — без регистра.
- Слова hidden/failed — примеры, замените текстом своего сервера. Вместо навыка можно указать serial или lastobject для использования предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

### `UO.WaitingForJournalText(startTime, maxDelay, text)` — `UO.WaitingForJournalText(Integer,Integer,String)`

**Параметры:** `startTime` (Integer), `maxDelay` (Integer), `text` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-6#helper-60c509d6f676290f).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer)`

**Параметры:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-7#helper-7079f0ee6b874760).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer)`

**Параметры:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-C#helper-ce2381fc2620aeb5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, skillNameOrObjectId)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer,Any)`

**Параметры:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer), `skillNameOrObjectId` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](RU-Runtime-Helpers-A#helper-a2530ebebb1f3490).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](RU-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](RU-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillNameOrObjectId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](RU-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](RU-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](RU-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(entry.Timestamp)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](RU-Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, timeout)))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)

        {

            int timeout = Math.Max(0, maxDelay);

            bool exactMatch = equals != 0;

            bool caseInsensitive = ignoreCase != 0;

            string pattern = text ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            SelectJournalEntry(null);



            TriggerWaitAction(skillNameOrObjectId);



            do

            {

                int journalCount = Math.Max(0, bridge.JournalEntryCount());

                for (int index = 0; index < journalCount; index++)

                {

                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);

                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);

                    if (lineTime < 0 || lineTime < startTime)

                        continue;



                    string journalText = entry.Text;

                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);

                    if (matchId >= 0)

                    {

                        SelectJournalEntry(entry);

                        foundedTextId = matchId;

                        return;

                    }

                }

                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));

            }

            while (true);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
