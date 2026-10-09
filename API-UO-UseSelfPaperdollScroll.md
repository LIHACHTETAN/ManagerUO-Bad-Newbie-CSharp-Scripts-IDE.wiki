# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Использует текущего персонажа, обычно открывая paperdoll.

## Точный синтаксис

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Использует текущего персонажа, обычно открывая paperdoll.

ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Использует текущего персонажа, обычно открывая paperdoll.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Использует текущего персонажа, обычно открывая paperdoll.

    # Использует текущего персонажа, обычно открывая paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Разбор параметров и выполнения:**

- Использует текущего персонажа, обычно открывая paperdoll.

### Явный вариант

```vb
# Явный вариант
#
# Использует текущего персонажа, обычно открывая paperdoll.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения
    # или нажатия элемента paperdoll; это обычный запрос UseObject для self.

    # ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Использует текущего персонажа, обычно открывая paperdoll.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
