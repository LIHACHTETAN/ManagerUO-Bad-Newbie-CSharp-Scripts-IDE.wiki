# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає state.UserStatics.

## Точний синтаксис

```text
UO.GetUserStatics() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array рядків [id, serializedText], відсортованих за id. Кожен id - Integer, serializedText - String; порожній словник дає порожній масив.

## Поведінка

- Читає state.UserStatics. Геометрична запис зберігається як "graphic|x|y|z|hue|map"; Старий текстовий запис AddUserStatic може мати інший формат. Це локальні записи користувача, не всі статики карти.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. GetUserStatics

Читає state.UserStatics.

Array рядків [id, serializedText], відсортованих за id. Кожен id - Integer, serializedText - String; порожній словник дає порожній масив.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetUserStatics`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає state.UserStatics.
#
# Array рядків [id, serializedText], відсортованих за id. Кожен id - Integer, serializedText -
# String; порожній словник дає порожній масив.

Sub Main()
    # Читає state.UserStatics.

    # Читає state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Пояснення параметрів і виконання:**

- Читає state.UserStatics.

### Явний варіант

```vb
# Явний варіант
#
# Читає state.UserStatics.
#
# Array рядків [id, serializedText], відсортованих за id. Кожен id - Integer, serializedText -
# String; порожній словник дає порожній масив.

Sub Main()
    # Читає state.UserStatics. Геометрична запис зберігається як "graphic|x|y|z|hue|map"; старі
    # Текстові записи AddUserStatic можуть мати інший формат. Це локальні користувачі
    # записи, не всі статики картки.

    # Читає state.UserStatics. Геометрична запис зберігається як "graphic|x|y|z|hue|map"; Старий текстовий запис AddUserStatic може мати інший формат. Це локальні записи користувача, не всі статики карти.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Читає state.UserStatics. Геометрична запис зберігається як "graphic|x|y|z|hue|map"; Старий текстовий запис AddUserStatic може мати інший формат. Це локальні записи користувача, не всі статики карти.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає state.UserStatics.
#
# Array рядків [id, serializedText], відсортованих за id. Кожен id - Integer, serializedText -
# String; порожній словник дає порожній масив.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
