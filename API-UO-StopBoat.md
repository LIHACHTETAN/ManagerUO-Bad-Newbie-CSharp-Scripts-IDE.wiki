# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает остановку движения лодки.

## Точный синтаксис

```text
UO.StopBoat() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без Player) и speed=0. Запрос не возвращает серверное положение лодки.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает остановку движения лодки.

StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без Player) и speed=0. Запрос не возвращает серверное положение лодки.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без Player) и speed=0. Запрос не возвращает серверное положение лодки.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopBoat`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает остановку движения лодки.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает остановку движения лодки.

    # Запрашивает остановку движения лодки.
    UO.StopBoat()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает остановку движения лодки.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает остановку движения лодки.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без
    # Player) и speed=0. Запрос не возвращает серверное положение лодки.

    # StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без Player) и speed=0. Запрос не возвращает серверное положение лодки.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Разбор параметров и выполнения:**

- StopBoat вызывает BoatMovingManager.MoveRequest с направлением Player.Direction (или North без Player) и speed=0. Запрос не возвращает серверное положение лодки.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает остановку движения лодки.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
