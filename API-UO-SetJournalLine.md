# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.

## Точный синтаксис

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Параметры

- `index` — Для формы (index,text): текущий индекс от 0, где 0 — новая строка. Для формы (index): количество пропускаемых старых строк от начала внутреннего буфера, не индекс Journal; 0 снимает ограничение. Отрицательная одноаргументная граница ограничивается 0.
- `StringIndex` — Имя index в совместимой двухаргументной регистрации: текущий индекс Journal от 0.
- `text` — Новый текст существующей строки, включая пустую строку. Обязателен в форме замены текста.
- `Text` — То же значение text в совместимой регистрации.

## Возвращает

Unit — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не меняет. Одноаргументная форма не изменяет текст.

## Поведение

- Замена локальная, серверу ничего не отправляется. Поля автора/времени сохраняются. Уже выбранный снимок текста остаётся прежним до повторного Journal или поиска.
- Одноаргументная граница — устаревшее расширение: число старых строк в текущем буфере; при вытеснении/удалении записей его смысл сдвигается. Для надёжной границы между действиями используйте InJournalBetweenTimes с Now().

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetJournalLine

Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.

Зарегистрированные формы:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

Замена локальная, серверу ничего не отправляется. Поля автора/времени сохраняются. Уже выбранный снимок текста остаётся прежним до повторного Journal или поиска.

Проверенный фрагмент C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetJournalLine`.

#### 2. SetJournalLine

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Одноаргументная граница — устаревшее расширение: число старых строк в текущем буфере; при вытеснении/удалении записей его смысл сдвигается. Для надёжной границы между действиями используйте InJournalBetweenTimes с Now().

Проверенный фрагмент C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Первичный справочник двухаргументной формы:  .

Проверенный фрагмент C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Первичный справочник двухаргументной формы:  .

Проверенный фрагмент C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetJournalLine`.

#### 5. SetJournalLine

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Первичный справочник двухаргументной формы:  .

Проверенный фрагмент C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetJournalLine`.

Unit — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не меняет. Одноаргументная форма не изменяет текст.


## Примеры

### Пометить последнюю строку

```vb
# Пометить последнюю строку
#
# Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.
#
# Unit — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не
# меняет. Одноаргументная форма не изменяет текст.

SUB Main()
    # 0 — новая строка; второй аргумент — её новый полный текст.
    # Это меняет локальный буфер. Между чтением и записью могут приходить новые сообщения; индекс не
    # является постоянным ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — новая строка; второй аргумент — её новый полный текст.
- Это меняет локальный буфер. Между чтением и записью могут приходить новые сообщения; индекс не является постоянным ID.

### Заменить текст пустой строкой

```vb
# Заменить текст пустой строкой
#
# Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.
#
# Unit — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не
# меняет. Одноаргументная форма не изменяет текст.

SUB Main()
    # Пустая строка заменяет текст, но не удаляет запись и её автора.
    # Неверный индекс пропускается. exists может быть TRUE даже при text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Разбор параметров и выполнения:**

- Пустая строка заменяет текст, но не удаляет запись и её автора.
- Неверный индекс пропускается. exists может быть TRUE даже при text="".

### Снять ограничение поиска

```vb
# Снять ограничение поиска
#
# Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.
#
# Unit — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не
# меняет. Одноаргументная форма не изменяет текст.

SUB Main()
    # Один аргумент 0 означает не пропускать старые строки; это другая форма команды.
    # Поиск без ограничения и без учёта регистра. Никакой текст этой формой не заменяется.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Разбор параметров и выполнения:**

- Один аргумент 0 означает не пропускать старые строки; это другая форма команды.
- Поиск без ограничения и без учёта регистра. Никакой текст этой формой не заменяется.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
