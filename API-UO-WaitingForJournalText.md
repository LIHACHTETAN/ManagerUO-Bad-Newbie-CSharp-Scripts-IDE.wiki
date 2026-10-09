# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.

## Точный синтаксис

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Параметры

- `startTime` — Обязательная метка Now(), Integer миллисекунд от начала runtime. Проверяются строки с меткой не меньше startTime; 0 включает записи с нулевой меткой.
- `maxDelay` — Обязательный максимум ожидания в миллисекундах. 0 и отрицательные значения означают один немедленный проход, а не бесконечное ожидание.
- `text` — Искомая подстрока или несколько альтернатив через |, например success|failed. Пробелы по краям каждой альтернативы удаляются, пустые альтернативы пропускаются. Это обычный текст, не регулярное выражение. Используйте непустой шаблон.
- `equals` — Необязательный Integer: 0 (по умолчанию) — подстрока; ненулевое значение — весь текст должен совпасть с одной альтернативой.
- `ignoreCase` — Необязательный Integer: 0 (по умолчанию) — учитывать регистр; ненулевое — не учитывать.
- `skillNameOrObjectId` — Необязательный навык по имени, serial/hex-строка или разрешаемый алиас объекта. Сначала распознаётся название навыка, иначе используется объект. 0/пустая строка отключают действие. Навык/предмет запускается один раз перед поиском.

## Возвращает

Unit — возвращаемого значения нет, не присваивайте вызов переменной. После завершения GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.

## Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WaitingForJournalText

Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.

Зарегистрированные формы:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.

Проверенный фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingForJournalText`.

#### 2. WaitingForJournalText

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

Проверенный фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingForJournalText`.

#### 3. WaitingForJournalText

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

Проверенный фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingForJournalText`.

#### 4. WaitingForJournalText

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

Проверенный фрагмент C#:
```csharp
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

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingForJournalText`.

#### 5. JournalEntryCount

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

Проверенный фрагмент C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `JournalEntryCount`.

#### 6. Wait

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Опрос с паузой до 25 мс; остановка скрипта прерывает его. Пустой список альтернатив не находит текст. Для Boolean результата используйте WaitJournalLine с его собственными параметрами и смыслом нулевого тайм-аута.

Проверенный фрагмент C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Wait`.

Unit — возвращаемого значения нет, не присваивайте вызов переменной. После завершения GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.


## Примеры

### Ожидать одну подстроку

```vb
# Ожидать одну подстроку
#
# Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.
#
# Unit — возвращаемого значения нет, не присваивайте вызов переменной. После завершения
# GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись
# удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.

SUB Main()
    # startTime — метка до ожидания; maxDelay=2000 мс; сравнение подстроки с учётом регистра.
    # Команда не возвращает TRUE/FALSE: проверяется выбранная запись.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- startTime — метка до ожидания; maxDelay=2000 мс; сравнение подстроки с учётом регистра.
- Команда не возвращает TRUE/FALSE: проверяется выбранная запись.

### Точное совпадение без регистра

```vb
# Точное совпадение без регистра
#
# Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.
#
# Unit — возвращаемого значения нет, не присваивайте вызов переменной. После завершения
# GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись
# удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.

SUB Main()
    # startTime=0; maxDelay=0 — один проход. equals=1 — весь текст, ignoreCase=1 — без регистра.
    # Выводится номер альтернативы 0 или 1; длинная строка с дополнительными словами не подойдёт.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- startTime=0; maxDelay=0 — один проход. equals=1 — весь текст, ignoreCase=1 — без регистра.
- Выводится номер альтернативы 0 или 1; длинная строка с дополнительными словами не подойдёт.

### Запустить навык и ожидать результат

```vb
# Запустить навык и ожидать результат
#
# Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.
#
# Unit — возвращаемого значения нет, не присваивайте вызов переменной. После завершения
# GetFoundedTextIndex >= 0 означает, что выбранная запись ещё доступна; -1 — не найдено/запись
# удалена. GetFoundedTextID показывает совпавшую альтернативу только при успешном выборе.

SUB Main()
    # Шестой аргумент Hiding запускает навык один раз. equals=0 — подстрока, ignoreCase=1 — без
    # регистра.
    # Слова hidden/failed — примеры, замените текстом своего сервера. Вместо навыка можно указать
    # serial или lastobject для использования предмета.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Шестой аргумент Hiding запускает навык один раз. equals=0 — подстрока, ignoreCase=1 — без регистра.
- Слова hidden/failed — примеры, замените текстом своего сервера. Вместо навыка можно указать serial или lastobject для использования предмета.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
