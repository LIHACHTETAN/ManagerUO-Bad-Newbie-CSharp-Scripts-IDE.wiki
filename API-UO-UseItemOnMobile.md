# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Готовит цель персонажа и использует предмет.

## Точный синтаксис

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Параметры

- `ItemSerial` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `TargetSerial` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.
- Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Готовит цель персонажа и использует предмет.

ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.

Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

#### 3. UseObject

Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Готовит цель персонажа и использует предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Готовит цель персонажа и использует предмет.

    # Готовит цель персонажа и использует предмет.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Разбор параметров и выполнения:**

- Готовит цель персонажа и использует предмет.

### Явный вариант

```vb
# Явный вариант
#
# Готовит цель персонажа и использует предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем
    # bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не
    # обновляют runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Готовит цель персонажа и использует предмет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования
    # предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость
    # действия.

    # Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
