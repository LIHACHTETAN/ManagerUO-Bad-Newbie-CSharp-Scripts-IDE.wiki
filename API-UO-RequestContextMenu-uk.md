# UO.RequestContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимагає контекстне меню об'єкта.

## Точний синтаксис

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається GetContextMenu; команда не вибирає рядок меню.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Вимагає контекстне меню об'єкта.

Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається GetContextMenu; команда не вибирає рядок меню.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RequestContextMenu

Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається GetContextMenu; команда не вибирає рядок меню.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequestContextMenu`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Вимагає контекстне меню об'єкта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Вимагає контекстне меню об'єкта.

    # Вимагає контекстне меню об'єкта.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Вимагає контекстне меню об'єкта.

### Явний варіант

```vb
# Явний варіант
#
# Вимагає контекстне меню об'єкта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається
    # GetContextMenu; команда не вибирає рядок меню.

    # Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається GetContextMenu; команда не вибирає рядок меню.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge викликає GameActions.OpenPopupMenu. Відповідь зберігається окремо та читається GetContextMenu; команда не вибирає рядок меню.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Вимагає контекстне меню об'єкта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування
    # підтвердження немає.

    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists перевіряє лише локальне завантаження об'єкта
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-RequestContextMenu) · [en](API-UO-RequestContextMenu-en) · [uk](API-UO-RequestContextMenu-uk) · [de](API-UO-RequestContextMenu-de) · [fr](API-UO-RequestContextMenu-fr) · [it](API-UO-RequestContextMenu-it) · [es](API-UO-RequestContextMenu-es) · [zh-tw](API-UO-RequestContextMenu-zh-tw) · [ja](API-UO-RequestContextMenu-ja) · [ko](API-UO-RequestContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
