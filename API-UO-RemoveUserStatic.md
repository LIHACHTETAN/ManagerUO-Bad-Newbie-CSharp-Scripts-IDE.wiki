# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет пользовательскую static-запись по ID.

## Точный синтаксис

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Параметры

- `ID` — Integer ID, возвращённый AddUserStatic; не graphic/type.

## Возвращает

Integer Boolean: 1 — запись была и удалена, 0 — ID отсутствовал.

## Поведение

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.
- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Удаляет пользовательскую static-запись по ID.

Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

Integer Boolean: 1 — запись была и удалена, 0 — ID отсутствовал.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RemoveUserStatic`.

Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Удаляет пользовательскую static-запись по ID.
#
# Integer Boolean: 1 — запись была и удалена, 0 — ID отсутствовал.

Sub Main()
    # Удаляет пользовательскую static-запись по ID.

    # Удаляет пользовательскую static-запись по ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Разбор параметров и выполнения:**

- Удаляет пользовательскую static-запись по ID.

### Явный вариант

```vb
# Явный вариант
#
# Удаляет пользовательскую static-запись по ID.
#
# Integer Boolean: 1 — запись была и удалена, 0 — ID отсутствовал.

Sub Main()
    # Сначала state.UserStatics.Remove; только при успешном удалении вызывается
    # bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

    # Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Сначала state.UserStatics.Remove; только при успешном удалении вызывается bridge.RemoveUserStatic(id). Удаление не относится к стандартным статикам файлов карты.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Удаляет пользовательскую static-запись по ID.
#
# Integer Boolean: 1 — запись была и удалена, 0 — ID отсутствовал.

Sub Main()
    # Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и
    # другие ID не меняются.

    # Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Локальная пользовательская геометрия удаляется из текущего состояния. Серверные предметы и другие ID не меняются.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
