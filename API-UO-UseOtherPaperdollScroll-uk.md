# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.

## Точний синтаксис

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає на її відкриття.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.

ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає на її відкриття.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає на її відкриття.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.

    # Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.

### Явний варіант

```vb
# Явний варіант
#
# Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll та
    # не чекає її відкриття.

    # ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає на її відкриття.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає на її відкриття.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Використовує зазначений serial через bridge.UseObject, зазвичай відкриваючи персонаж paperdoll.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
