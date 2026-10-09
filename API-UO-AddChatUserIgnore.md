# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер.

## Точный синтаксис

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Параметры

- `UserName` — имя отправителя журнала. Пустое или состоящее из пробелов значение игнорируется; пробелы по краям удаляются.

## Возвращает

`Unit`. Команда не возвращает признак успешного добавления.

## Поведение

- Сравнение имени отправителя выполняется без учёта регистра. Сообщения от совпавшего имени скрываются локальным фильтром журнала; это не блокировка игрока на сервере. `UO.ClearChatUserIgnore()` очищает весь локальный список имён. Очистка фильтра не восстанавливает записи, уже исключённые из отображения.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер. В этой стадии вызываются `AddChatUserIgnore`. Сравнение имени отправителя выполняется без учёта регистра. Сообщения от совпавшего имени скрываются локальным фильтром журнала; это не блокировка игрока на сервере. `UO.ClearChatUserIgnore()` очищает весь локальный список имён. Очистка фильтра не восстанавливает записи, уже исключённые из отображения.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

Метод `AddChatUserIgnore` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

Метод `AddYokoIgnoredUser` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

Метод `ShouldDisplay` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `ShouldDisplay`.

Итог внешней команды: `Unit`. Команда не возвращает признак успешного добавления.


## Примеры

### Скрывать новые записи журнала от этого имени в текущем клиенте.

```vb
# Скрывать новые записи журнала от этого имени в текущем клиенте.
#
# Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в
# этом клиенте и не отправляет запрос на сервер.
#
# `Unit`. Команда не возвращает признак успешного добавления.

SUB Main()
    # Скрывать новые записи журнала от этого имени в текущем клиенте.

    # Скрывать новые записи журнала от этого имени в текущем клиенте.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Разбор параметров и выполнения:**

- Скрывать новые записи журнала от этого имени в текущем клиенте.

### Передать имя через строковую переменную.

```vb
# Передать имя через строковую переменную.
#
# Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в
# этом клиенте и не отправляет запрос на сервер.
#
# `Unit`. Команда не возвращает признак успешного добавления.

SUB Main()
    # Передать имя через строковую переменную.

    # Передать имя через строковую переменную.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Разбор параметров и выполнения:**

- Передать имя через строковую переменную.

### Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.

```vb
# Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.
#
# Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в
# этом клиенте и не отправляет запрос на сервер.
#
# `Unit`. Команда не возвращает признак успешного добавления.

SUB Main()
    # Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.

    # Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Разбор параметров и выполнения:**

- Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
