# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє наявність ID у користувачах static-записах.

## Точний синтаксис

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Параметри

- `id` — Integer ID AddUserStatic; не graphic/type і не serial.

## Повертає

Integer Boolean: 1 – ключ є у state.UserStatics, 0 – відсутній.

## Поведінка

- Перевіряється лише ContainsKey у runtime-словнику. Видимість об'єкта на карті, успішне створення об'єкта bridge і серверний світ не перевіряються.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UserStaticExists

Перевіряє наявність ID у користувачах static-записах.

Integer Boolean: 1 – ключ є у state.UserStatics, 0 – відсутній.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UserStaticExists`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Перевіряє наявність ID у користувачах static-записах.
#
# Integer Boolean: 1 – ключ є у state.UserStatics, 0 – відсутній.

Sub Main()
    # Перевіряє наявність ID у користувачах static-записах.

    # Перевіряє наявність ID у користувачах static-записах.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Пояснення параметрів і виконання:**

- Перевіряє наявність ID у користувачах static-записах.

### Явний варіант

```vb
# Явний варіант
#
# Перевіряє наявність ID у користувачах static-записах.
#
# Integer Boolean: 1 – ключ є у state.UserStatics, 0 – відсутній.

Sub Main()
    # Перевіряється лише ContainsKey у runtime-словнику. Видимість об'єкта на карті, успішне
    # створення bridge-об'єкта та серверний світ не перевіряються.

    # Перевіряється лише ContainsKey у runtime-словнику. Видимість об'єкта на карті, успішне створення об'єкта bridge і серверний світ не перевіряються.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Перевіряється лише ContainsKey у runtime-словнику. Видимість об'єкта на карті, успішне створення об'єкта bridge і серверний світ не перевіряються.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Перевіряє наявність ID у користувачах static-записах.
#
# Integer Boolean: 1 – ключ є у state.UserStatics, 0 – відсутній.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
