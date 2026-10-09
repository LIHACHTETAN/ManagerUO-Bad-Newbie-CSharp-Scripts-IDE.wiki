# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет именованный alias serial в состоянии runtime.

## Точный синтаксис

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Параметры

- `name` — Имя alias как текст, регистр обрабатывает Objects-словарь.
- `object` — Serial/алиас через Arg/GetObject. Имя и serial идут в этом порядке.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.
- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Сохраняет именованный alias serial в состоянии runtime.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Сохраняет именованный alias serial в состоянии runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Сохраняет именованный alias serial в состоянии runtime.

    # Сохраняет именованный alias serial в состоянии runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет именованный alias serial в состоянии runtime.

### Явный вариант

```vb
# Явный вариант
#
# Сохраняет именованный alias serial в состоянии runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора
    # нет; существование serial не проверяется.

    # ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Сохраняет именованный alias serial в состоянии runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При
    # последующих вызовах alias разрешается заново.

    # Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
