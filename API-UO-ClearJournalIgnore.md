# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все текстовые фильтры JournalManager.

## Точный синтаксис

```text
UO.ClearJournalIgnore() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Удаление фильтров не удаляет историю и не отменяет фильтры имён AddChatUserIgnore.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет все текстовые фильтры JournalManager. В этой стадии вызываются `ClearJournalIgnore`. Удаление фильтров не удаляет историю и не отменяет фильтры имён AddChatUserIgnore.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

Метод `ClearJournalIgnore` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

Метод `ClearYokoIgnoredText` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `ClearYokoIgnoredText`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет все текстовые фильтры JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет все текстовые фильтры JournalManager.

    # Удаляет все текстовые фильтры JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет все текстовые фильтры JournalManager.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет все текстовые фильтры JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Снова разрешить отображение текста You see.

    # Снова разрешить отображение текста You see.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Снова разрешить отображение текста You see.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет все текстовые фильтры JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
