# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет предел сохраняемой истории журналов клиента.

## Точный синтаксис

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Параметры

- `newLength` — Число записей, преобразуемое в Integer. Runtime ограничивает снизу до 1; JournalManager ограничивает сверху Constants.MAX_JOURNAL_HISTORY_COUNT.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Сохраняет state.JournalLength, затем вызывает SetJournalLength. JournalManager уменьшает существующую историю, удаляя самые старые записи до нового лимита. Отфильтрованные записи и отображение журнала — отдельные механизмы.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Меняет предел сохраняемой истории журналов клиента. В этой стадии вызываются `SetJournalLength`. Читается или изменяется состояние `JournalLength`. Сохраняет state.JournalLength, затем вызывает SetJournalLength. JournalManager уменьшает существующую историю, удаляя самые старые записи до нового лимита. Отфильтрованные записи и отображение журнала — отдельные механизмы.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

Метод `SetJournalLength` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `SetJournalLength`.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetJournalLength`.

#### 3. SetYokoHistoryLimit

Метод `SetYokoHistoryLimit` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `SetYokoHistoryLimit`.

#### 4. SetJournalLength

Метод `SetJournalLength` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `SetJournalLength`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### История на 100 записей

```vb
# История на 100 записей
#
# Меняет предел сохраняемой истории журналов клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Новый предел ограничивает число сохраняемых записей.

    # Новый предел ограничивает число сохраняемых записей.
    UO.ChangeJournalLength(100)
END SUB
```

**Разбор параметров и выполнения:**

- Новый предел ограничивает число сохраняемых записей.

### Минимальная история

```vb
# Минимальная история
#
# Меняет предел сохраняемой истории журналов клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # При уменьшении лимита старые записи удаляются.

    # При уменьшении лимита старые записи удаляются.
    UO.ChangeJournalLength(1)
END SUB
```

**Разбор параметров и выполнения:**

- При уменьшении лимита старые записи удаляются.

### Нулевой ввод

```vb
# Нулевой ввод
#
# Меняет предел сохраняемой истории журналов клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Ноль нормализуется в 1, а не очищает журнал.

    # Ноль нормализуется в 1, а не очищает журнал.
    UO.ChangeJournalLength(0)
END SUB
```

**Разбор параметров и выполнения:**

- Ноль нормализуется в 1, а не очищает журнал.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
