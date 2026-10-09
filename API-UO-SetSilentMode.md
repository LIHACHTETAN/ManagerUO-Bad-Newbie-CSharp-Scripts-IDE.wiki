# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет локальный флаг SilentMode runtime.

## Точный синтаксис

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Меняет локальный флаг SilentMode runtime.

Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GumpLinesResult`.

Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.


## Примеры

### Прямой вызов

```vb

Sub Main()
    # Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в
    # текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый
    # массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

    UO.SetSilentMode(1)
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

### Явный вариант

```vb

Sub Main()
    # Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в
    # текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый
    # массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

    UO.SetSilentMode(0)
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

### Полная вспомогательная функция

```vb

Sub Main()
    # Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в
    # текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый
    # массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
