# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.

## Точний синтаксис

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Параметри

- `startTime` — Обов'язкова мітка Now(), Integer мілісекунд від початку runtime. Перевіряються рядки з міткою не менше за startTime; 0 включає записи з нульовою міткою.
- `maxDelay` — Обов'язковий максимум очікування у мілісекундах. 0 та негативні значення означають один негайний прохід, а не нескінченне очікування.
- `text` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `equals` — Необов'язковий Integer: 0 (за замовчуванням) - підрядок; ненульове значення - весь текст має збігатися з однією альтернативою.
- `ignoreCase` — Необов'язковий Integer: 0 (за замовчуванням) - враховувати регістр; ненульове - не враховувати.
- `skillNameOrObjectId` — Необов'язкова навичка по імені, serial/hex-рядок або аліас об'єкта, що дозволяється. Спочатку розпізнається назва навички, інакше використовується об'єкт. 0/порожній рядок відключають дію. Навичка/предмет запускається один раз перед пошуком.

## Повертає

Unit — значення, що повертається немає, не привласнюйте виклик змінної. Після завершення GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для Boolean результату використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitingForJournalText

Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.

Зареєстровані форми:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingForJournalText`.

#### 2. WaitingForJournalText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для результату Boolean використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

Перевірений фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingForJournalText`.

#### 3. WaitingForJournalText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для результату Boolean використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

Перевірений фрагмент C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingForJournalText`.

#### 4. WaitingForJournalText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для результату Boolean використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

Перевірений фрагмент C#:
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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingForJournalText`.

#### 5. JournalEntryCount

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для результату Boolean використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

Перевірений фрагмент C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `JournalEntryCount`.

#### 6. Wait

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для результату Boolean використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

Перевірений фрагмент C#:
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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Wait`.

Unit — значення, що повертається немає, не привласнюйте виклик змінної. Після завершення GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.


## Приклади

### Чекати на один підрядок

```vb
# Чекати на один підрядок
#
# Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.
#
# Unit — значення, що повертається немає, не привласнюйте виклик змінної. Після завершення
# GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис
# видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

SUB Main()
    # startTime - мітка до очікування; maxDelay=2000 мс; порівняння підрядки з урахуванням регістру.
    # Команда не повертає TRUE/FALSE: перевіряється вибраний запис.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- startTime - мітка до очікування; maxDelay=2000 мс; порівняння підрядки з урахуванням регістру.
- Команда не повертає TRUE/FALSE: перевіряється вибраний запис.

### Точний збіг без регістру

```vb
# Точний збіг без регістру
#
# Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.
#
# Unit — значення, що повертається немає, не привласнюйте виклик змінної. Після завершення
# GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис
# видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

SUB Main()
    # startTime=0; maxDelay = 0 - один прохід. equals=1 – весь текст, ignoreCase=1 – без регістру.
    # Виводиться номер альтернативи 0 чи 1; довгий рядок із додатковими словами не підійде.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- startTime=0; maxDelay = 0 - один прохід. equals=1 – весь текст, ignoreCase=1 – без регістру.
- Виводиться номер альтернативи 0 чи 1; довгий рядок із додатковими словами не підійде.

### Запустити навичку та очікувати результату

```vb
# Запустити навичку та очікувати результату
#
# Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.
#
# Unit — значення, що повертається немає, не привласнюйте виклик змінної. Після завершення
# GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис
# видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

SUB Main()
    # Шостий аргумент Hiding запускає навичку один раз. equals = 0 - підрядок, ignoreCase = 1 - без
    # регістру.
    # Слова hidden/failed — приклади, замініть текст свого сервера. Замість навички можна вказати
    # serial або lastobject для використання предмета.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Шостий аргумент Hiding запускає навичку один раз. equals = 0 - підрядок, ignoreCase = 1 - без регістра.
- Слова hidden/failed — приклади, замініть текст свого сервера. Замість навички можна вказати serial або lastobject для використання предмета.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
