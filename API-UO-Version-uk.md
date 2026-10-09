# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує назву та версію runtime продукту.

## Точний синтаксис

```text
UO.Version() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion через SystemMessage. Це рядок у журналі, який не повертається номер версії.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Друкує назву та версію runtime продукту.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Друкує назву та версію runtime продукту.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Друкує назву та версію runtime продукту.

    # Друкує назву та версію runtime продукту.
    UO.Version()
End Sub
```

**Пояснення параметрів і виконання:**

- Друкує назву та версію runtime продукту.

### Явний варіант

```vb
# Явний варіант
#
# Друкує назву та версію runtime продукту.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion
    # через SystemMessage. Це рядок у журналі, який не повертається номер версії.

    # ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion через SystemMessage. Це рядок у журналі, який не повертається номер версії.
    UO.Version()
    UO.Help()
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion через SystemMessage. Це рядок у журналі, який не повертається номер версії.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Друкує назву та версію runtime продукту.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює або показує лише вказані локальні дані. Серверного підтвердження у цієї
    # команди немає.

    # Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
