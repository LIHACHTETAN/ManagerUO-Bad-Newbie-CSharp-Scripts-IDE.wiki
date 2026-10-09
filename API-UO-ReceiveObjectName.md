# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает имя объекта single-click запросом.

## Точный синтаксис

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `timeout` — Необязательный Integer, миллисекунды; по умолчанию 0. Отрицательное значение не добавляет ожидания.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.
- Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно; окончание ожидания может означать timeout.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ReceiveObjectName

Запрашивает имя объекта single-click запросом.

Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ReceiveObjectName`.

Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно; окончание ожидания может означать timeout.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает имя объекта single-click запросом.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает имя объекта single-click запросом.

    # Запрашивает имя объекта single-click запросом.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает имя объекта single-click запросом.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает имя объекта single-click запросом.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id)
    # пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.

    # Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает имя объекта single-click запросом.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно;
    # окончание ожидания может означать timeout.

    # Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно; окончание ожидания может означать timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно; окончание ожидания может означать timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
