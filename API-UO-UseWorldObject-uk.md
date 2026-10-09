# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.

## Точний синтаксис

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UserObject

Дозволяє serialOrName через GetObject та викликає UseObject. Рядкове ім'я — аліас об'єкта, не ім'я graphic/type.

У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UserObject`.

#### 2. UseObject

У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.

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
        UO.UseWorldObject(id)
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
    # У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук
    # у всьому серверному світі.

    # У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- У metadata зареєстровано прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.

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
        UO.UseWorldObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
