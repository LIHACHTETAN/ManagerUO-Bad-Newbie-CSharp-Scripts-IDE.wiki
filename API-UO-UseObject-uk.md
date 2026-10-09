# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.

## Точний синтаксис

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UseObject

Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.

GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UseObject`.

#### 2. UseObject

GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет
# не шукається за type.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет
    # не шукається за type.

    # Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.

### Явний варіант

```vb
# Явний варіант
#
# Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет
# не шукається за type.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse
    # значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.

    # GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує використання об'єкта serial. Bridge викликає GameActions.DoubleClick; предмет
# не шукається за type.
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
        UO.UseObject(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
