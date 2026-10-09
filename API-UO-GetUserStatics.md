# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает state.UserStatics.

## Точный синтаксис

```text
UO.GetUserStatics() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array строк [id, serializedText], отсортированных по id. Каждый id — Integer, serializedText — String; пустой словарь даёт пустой массив.

## Поведение

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. GetUserStatics

Читает state.UserStatics.

Array строк [id, serializedText], отсортированных по id. Каждый id — Integer, serializedText — String; пустой словарь даёт пустой массив.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetUserStatics`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает state.UserStatics.
#
# Array строк [id, serializedText], отсортированных по id. Каждый id — Integer, serializedText —
# String; пустой словарь даёт пустой массив.

Sub Main()
    # Читает state.UserStatics.

    # Читает state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Разбор параметров и выполнения:**

- Читает state.UserStatics.

### Явный вариант

```vb
# Явный вариант
#
# Читает state.UserStatics.
#
# Array строк [id, serializedText], отсортированных по id. Каждый id — Integer, serializedText —
# String; пустой словарь даёт пустой массив.

Sub Main()
    # Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые
    # текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские
    # записи, не все статики карты.

    # Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает state.UserStatics.
#
# Array строк [id, serializedText], отсортированных по id. Каждый id — Integer, serializedText —
# String; пустой словарь даёт пустой массив.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
