# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет наличие ID в пользовательских static-записях.

## Точный синтаксис

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Параметры

- `id` — Integer ID AddUserStatic; не graphic/type и не serial.

## Возвращает

Integer Boolean: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

## Поведение

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. UserStaticExists

Проверяет наличие ID в пользовательских static-записях.

Integer Boolean: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UserStaticExists`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Проверяет наличие ID в пользовательских static-записях.
#
# Integer Boolean: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

Sub Main()
    # Проверяет наличие ID в пользовательских static-записях.

    # Проверяет наличие ID в пользовательских static-записях.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Разбор параметров и выполнения:**

- Проверяет наличие ID в пользовательских static-записях.

### Явный вариант

```vb
# Явный вариант
#
# Проверяет наличие ID в пользовательских static-записях.
#
# Integer Boolean: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

Sub Main()
    # Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное
    # создание bridge-объекта и серверный мир не проверяются.

    # Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Проверяется только ContainsKey в runtime-словаре. Видимость объекта на карте, успешное создание bridge-объекта и серверный мир не проверяются.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Проверяет наличие ID в пользовательских static-записях.
#
# Integer Boolean: 1 — ключ есть в state.UserStatics, 0 — отсутствует.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
