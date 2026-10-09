# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

## Точный синтаксис

```text
UO.ClearChatUserIgnore() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Удаление фильтров не удаляет записи истории и не отменяет текстовые фильтры AddJournalIgnore.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет все регистронезависимые фильтры имён отправителей JournalManager. В этой стадии вызываются `ClearChatUserIgnore`. Удаление фильтров не удаляет записи истории и не отменяет текстовые фильтры AddJournalIgnore.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

Метод `ClearChatUserIgnore` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

Метод `ClearYokoIgnoredUsers` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `ClearYokoIgnoredUsers`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

    # Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Снова разрешить отображение сообщений от имени Vendor.

    # Снова разрешить отображение сообщений от имени Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Снова разрешить отображение сообщений от имени Vendor.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
