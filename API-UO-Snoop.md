# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Использует контейнер/объект, обычно запрашивая его открытие.

## Точный синтаксис

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Параметры

- `container` — Необязательный serial/алиас. По умолчанию bridge.LastTarget. Команда не проверяет IsContainer или принадлежность.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Использует контейнер/объект, обычно запрашивая его открытие.

ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Использует контейнер/объект, обычно запрашивая его открытие.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Использует контейнер/объект, обычно запрашивая его открытие.

    # Использует контейнер/объект, обычно запрашивая его открытие.
    UO.Snoop()
End Sub
```

**Разбор параметров и выполнения:**

- Использует контейнер/объект, обычно запрашивая его открытие.

### Явный вариант

```vb
# Явный вариант
#
# Использует контейнер/объект, обычно запрашивая его открытие.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный
    # double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.

    # ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Использует контейнер/объект, обычно запрашивая его открытие.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания
    # подтверждения нет.

    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
