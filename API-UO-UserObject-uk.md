# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.

## Точний синтаксис

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UserObject

Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.

Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UserObject`.

#### 2. UseObject

Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Дозволяє serialOrName через GetObject та викликає UseObject. Строкове ім'я - аліас об'єкта, не
# ім'я graphic/type.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Дозволяє serialOrName через GetObject та викликає UseObject. Строкове ім'я - аліас об'єкта, не
    # ім'я graphic/type.

    # Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.

### Явний варіант

```vb
# Явний варіант
#
# Дозволяє serialOrName через GetObject та викликає UseObject. Строкове ім'я - аліас об'єкта, не
# ім'я graphic/type.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і
    # не додає ім'я AddObject.

    # Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Дозволяє serialOrName через GetObject та викликає UseObject. Строкове ім'я - аліас об'єкта, не
# ім'я graphic/type.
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
        UO.UserObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
