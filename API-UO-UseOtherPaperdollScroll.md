# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

## Точный синтаксис

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

    # Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

### Явный вариант

```vb
# Явный вариант
#
# Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и
    # не ждёт её открытия.

    # ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания
    # подтверждения нет.

    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists проверяет только локальную загрузку объекта
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
