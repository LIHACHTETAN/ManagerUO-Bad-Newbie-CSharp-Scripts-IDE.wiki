# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює правило паузи скриптів у разі втрати з'єднання.

## Точний синтаксис

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Параметри

- `Value` — 0 вимикає; будь-яке ненульове ціле включає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже запущені скрипти не одержують тут команду PauseResumeScript.
- Змінює налаштування клієнта. Значення не є результатом перевірки з'єднання та не підтверджує обробку сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Змінює правило паузи скриптів у разі втрати з'єднання.

SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже запущені скрипти не одержують тут команду PauseResumeScript.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже запущені скрипти не одержують тут команду PauseResumeScript.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetPauseScriptOnDisconnectStatus`.

Змінює налаштування клієнта. Значення не є результатом перевірки з'єднання та не підтверджує обробку сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює правило паузи скриптів у разі втрати з'єднання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює правило паузи скриптів у разі втрати з'єднання.

    # Змінює правило паузи скриптів у разі втрати з'єднання.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює правило паузи скриптів у разі втрати з'єднання.

### Явний варіант

```vb
# Явний варіант
#
# Змінює правило паузи скриптів у разі втрати з'єднання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже
    # запущені скрипти не одержують тут команду PauseResumeScript.

    # SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже запущені скрипти не одержують тут команду PauseResumeScript.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Пояснення параметрів і виконання:**

- SetPauseScriptOnDisconnectStatus задає _manager.PauseScriptsOnDisconnect = enabled != 0. Вже запущені скрипти не одержують тут команду PauseResumeScript.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює правило паузи скриптів у разі втрати з'єднання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює налаштування клієнта. Значення не є результатом перевірки з'єднання та не
    # підтверджує обробку сервером.

    # Змінює налаштування клієнта. Значення не є результатом перевірки з'єднання та не підтверджує обробку сервером.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode передається окремим аргументом
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює налаштування клієнта. Значення не є результатом перевірки з'єднання та не підтверджує обробку сервером.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
