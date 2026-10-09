# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає поточний профіль ClassicUO.

## Точний синтаксис

```text
UO.SaveConfig() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SaveConfig

Зберігає поточний профіль ClassicUO.

SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SaveConfig`.

#### 2. SaveConfig

SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SaveConfig`.

Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Зберігає поточний профіль ClassicUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Зберігає поточний профіль ClassicUO.

    # Зберігає поточний профіль ClassicUO.
    UO.SaveConfig()
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає поточний профіль ClassicUO.

### Явний варіант

```vb
# Явний варіант
#
# Зберігає поточний профіль ClassicUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує
    # налаштування локального профілю; шлях береться у ProfileManager.

    # SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Пояснення параметрів і виконання:**

- SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Зберігає поточний профіль ClassicUO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює або показує лише вказані локальні дані. Серверного підтвердження у цієї
    # команди немає.

    # Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
