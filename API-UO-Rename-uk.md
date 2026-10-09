# UO.Rename

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує зміну імені персонажа/вихованця.

## Точний синтаксис

```text
UO.Rename(mobile:Any, newName:Any) -> Unit
```

## Параметри

- `mobile` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `MobID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `newName` — Текст через ToString; зберігається як переданий.
- `NewName` — Текст через ToString; зберігається як переданий.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.
- Сервер перевіряє право перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Запитує зміну імені персонажа/вихованця.

Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. RenameMobile

Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RenameMobile`.

Сервер перевіряє право перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує зміну імені персонажа/вихованця.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує зміну імені персонажа/вихованця.

    # Запитує зміну імені персонажа/вихованця.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.Rename(id, "Companion")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує зміну імені персонажа/вихованця.

### Явний варіант

```vb
# Явний варіант
#
# Запитує зміну імені персонажа/вихованця.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial,
    # name). API не перевіряє CanChangeName і не змінює локальне Name сам.

    # Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.Rename(id, "Guardian")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Порядок serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує зміну імені персонажа/вихованця.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Сервер перевіряє право перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed;
    # запит не гарантує ухвалення імені.

    # Сервер перевіряє право перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # Перевірка локальної ознаки допускає надсилання запиту
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.Rename(id, name)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Сервер перевіряє право перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

---

[ru](API-UO-Rename) · [en](API-UO-Rename-en) · [uk](API-UO-Rename-uk) · [de](API-UO-Rename-de) · [fr](API-UO-Rename-fr) · [it](API-UO-Rename-it) · [es](API-UO-Rename-es) · [zh-tw](API-UO-Rename-zh-tw) · [ja](API-UO-Rename-ja) · [ko](API-UO-Rename-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
