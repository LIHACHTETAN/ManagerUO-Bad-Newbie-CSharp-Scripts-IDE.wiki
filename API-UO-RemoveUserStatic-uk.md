# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє користувача static-запис по ID.

## Точний синтаксис

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Параметри

- `ID` — Integer ID, повернутий AddUserStatic; немає graphic/type.

## Повертає

Integer Boolean: 1 - запис був і видалений, 0 - ID був відсутній.

## Поведінка

- Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.
- Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Видаляє користувача static-запис по ID.

Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.

Integer Boolean: 1 - запис був і видалений, 0 - ID був відсутній.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RemoveUserStatic`.

Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Видаляє користувача static-запис по ID.
#
# Integer Boolean: 1 - запис був і видалений, 0 - ID був відсутній.

Sub Main()
    # Видаляє користувача static-запис по ID.

    # Видаляє користувача static-запис по ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Пояснення параметрів і виконання:**

- Видаляє користувача static-запис по ID.

### Явний варіант

```vb
# Явний варіант
#
# Видаляє користувача static-запис по ID.
#
# Integer Boolean: 1 - запис був і видалений, 0 - ID був відсутній.

Sub Main()
    # Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається
    # bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.

    # Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge.RemoveUserStatic(id). Видалення не відноситься до стандартних статиків файлів картки.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Видаляє користувача static-запис по ID.
#
# Integer Boolean: 1 - запис був і видалений, 0 - ID був відсутній.

Sub Main()
    # Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та
    # Інші ID не змінюються.

    # Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
