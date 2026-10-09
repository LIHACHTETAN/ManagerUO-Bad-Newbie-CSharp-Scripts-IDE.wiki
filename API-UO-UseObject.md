# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.

## Точный синтаксис

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse значением UO.Timer; это момент запроса, а не подтверждение сервера.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. UseObject

Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.

GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse значением UO.Timer; это момент запроса, а не подтверждение сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseObject`.

#### 2. UseObject

GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse значением UO.Timer; это момент запроса, а не подтверждение сервера.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет
# не ищется по type.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет
    # не ищется по type.

    # Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет
# не ищется по type.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse
    # значением UO.Timer; это момент запроса, а не подтверждение сервера.

    # GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse значением UO.Timer; это момент запроса, а не подтверждение сервера.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- GetObject разрешает алиас; неизвестное имя даёт -1. После вызова runtime обновляет TicksUse значением UO.Timer; это момент запроса, а не подтверждение сервера.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет
# не ищется по type.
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
        UO.UseObject(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
