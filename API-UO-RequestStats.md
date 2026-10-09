# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает status персонажа по serial.

## Точный синтаксис

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает status персонажа по serial.

RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestStats`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает status персонажа по serial.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает status персонажа по serial.

    # Запрашивает status персонажа по serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает status персонажа по serial.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает status персонажа по serial.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив
    # характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.

    # RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- RequestStats вызывает RequestMobileStatus(_world, serial, true). Вызов не возвращает массив характеристик и не ждёт ответа; GetHP/GetStr после него читают локальную модель.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает status персонажа по serial.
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
        UO.RequestStats(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
