# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает открытие контейнера.

## Точный синтаксис

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `timeout` — Необязательный Integer, миллисекунды; по умолчанию 0. Отрицательное значение не добавляет ожидания.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.
- Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. OpenContainer

Запрашивает открытие контейнера.

Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `OpenContainer`.

Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает открытие контейнера.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает открытие контейнера.

    # Запрашивает открытие контейнера.
    UO.OpenContainer("lasttarget")
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает открытие контейнера.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает открытие контейнера.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза
    # фиксированная; наличие/содержимое контейнера не проверяется.

    # Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает открытие контейнера.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной
    # загрузки содержимого.

    # Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
