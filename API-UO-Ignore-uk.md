# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає або видаляє serial у звичайному списку ігнорування пошуку.

## Точний синтаксис

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `stateValue` — Необов'язковий режим. Число 0 вимикає, ненульове включає. Рядки "off", "false" (без урахування регістру) і рівно "0" вимикають; будь-який інший рядок включає. Без аргументу режиму додати.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials. Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.
- Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. Ignore

Додає або видаляє serial у звичайному списку ігнорування пошуку.

Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials. Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Ignore`.

#### 2. Ignore

Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials. Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.

Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Ignore`.

#### 3. Unignore

Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Unignore`.

Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Додає або видаляє serial у звичайному списку ігнорування пошуку.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Додає або видаляє serial у звичайному списку ігнорування пошуку.

    # Додає або видаляє serial у звичайному списку ігнорування пошуку.
    UO.Ignore("lasttarget")
End Sub
```

**Пояснення параметрів і виконання:**

- Додає або видаляє serial у звичайному списку ігнорування пошуку.

### Явний варіант

```vb
# Явний варіант
#
# Додає або видаляє serial у звичайному списку ігнорування пошуку.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials.
    # Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок
    # істинної: перелічені слова, що вимикають, обробляються окремо.

    # Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials. Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.
    UO.Ignore("lasttarget", "off")
End Sub
```

**Пояснення параметрів і виконання:**

- Ignore(id) викликає bridge.Ignore(serial), що додає serial до State.IgnoredSerials. Ignore (id, stateValue) вибирає Ignore або Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Додає або видаляє serial у звичайному списку ігнорування пошуку.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це фільтр пошуку, не приховування та не видалення об'єкта. Названі фільтри типів AddIgnoreList
    # зберігаються окремо.

    # Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
