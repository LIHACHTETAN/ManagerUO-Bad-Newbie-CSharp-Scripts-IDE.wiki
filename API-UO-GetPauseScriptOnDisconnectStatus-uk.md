# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає налаштування паузи скриптів при вимкненні менеджера.

## Точний синтаксис

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer 1 - PauseScriptsOnDisconnect включений; 0 - вимкнено.

## Поведінка

- Читає прапор менеджера, що не поточну паузу окремого скрипта. Сам виклик не ставить та не знімає паузу.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає налаштування паузи скриптів при вимкненні менеджера. У цій стадії викликаються `GetPauseScriptOnDisconnectStatus`. Читає прапор менеджера, що не поточну паузу окремого скрипта. Сам виклик не ставить та не знімає паузу.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

Метод `GetPauseScriptOnDisconnectStatus` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetPauseScriptOnDisconnectStatus`.

Підсумок зовнішньої команди: Integer 1 - PauseScriptsOnDisconnect включений; 0 - вимкнено.


## Приклади

### Прочитати налаштування

```vb
# Прочитати налаштування
#
# Читає налаштування паузи скриптів при вимкненні менеджера.
#
# Integer 1 - PauseScriptsOnDisconnect включений; 0 - вимкнено.

SUB Main()
    # Значення визначає налаштування менеджера.

    # Значення визначає налаштування менеджера.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Пояснення параметрів і виконання:**

- Значення визначає налаштування менеджера.

### Окремо перевірити з'єднання

```vb
# Окремо перевірити з'єднання
#
# Читає налаштування паузи скриптів при вимкненні менеджера.
#
# Integer 1 - PauseScriptsOnDisconnect включений; 0 - вимкнено.

SUB Main()
    # Прапор налаштування та з'єднання читаються незалежно.

    # Прапор налаштування та з'єднання читаються незалежно.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Пояснення параметрів і виконання:**

- Прапор налаштування та з'єднання читаються незалежно.

### Зберегти значення

```vb
# Зберегти значення
#
# Читає налаштування паузи скриптів при вимкненні менеджера.
#
# Integer 1 - PauseScriptsOnDisconnect включений; 0 - вимкнено.

SUB Main()
    # Змінна містить знімок налаштування на момент читання.

    # Змінна містить знімок налаштування на момент читання.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Пояснення параметрів і виконання:**

- Змінна містить знімок налаштування на момент читання.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
