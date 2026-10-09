# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает окно добродетелей персонажа.

## Точный синтаксис

```text
UO.ReqVirtuesGump() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает окно добродетелей персонажа.

RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestVirtuesGump`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает окно добродетелей персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает окно добродетелей персонажа.

    # Запрашивает окно добродетелей персонажа.
    UO.ReqVirtuesGump()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает окно добродетелей персонажа.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает окно добродетелей персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial
    # персонажа. Без Player запроса нет.

    # RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Разбор параметров и выполнения:**

- RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает окно добродетелей персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
