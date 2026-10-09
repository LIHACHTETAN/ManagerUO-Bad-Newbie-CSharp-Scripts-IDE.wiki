# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Задаёт контейнер приёма для будущего Grab.

## Точный синтаксис

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Параметры

- `id` — Необязательный serial/алиас. "my"/"backpack" — текущий рюкзак. Положительный ID сохраняется без проверки существования; 0/отрицательный/нет аргумента очищает настройку.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.
- После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetReceivingContainer

Задаёт контейнер приёма для будущего Grab.

Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetReceivingContainer`.

#### 2. SetReceivingContainer

Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.

После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UnsetReceivingContainer`.

После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Задаёт контейнер приёма для будущего Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Задаёт контейнер приёма для будущего Grab.

    # Задаёт контейнер приёма для будущего Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Разбор параметров и выполнения:**

- Задаёт контейнер приёма для будущего Grab.

### Явный вариант

```vb
# Явный вариант
#
# Задаёт контейнер приёма для будущего Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer
    # присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.

    # Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.
    UO.SetReceivingContainer()
End Sub
```

**Разбор параметров и выполнения:**

- Строка разрешается GetObject, кроме специальных my/backpack. Bridge.SetReceivingContainer присваивает State.ReceivingContainer. Перенос предмета этим вызовом не выполняется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Задаёт контейнер приёма для будущего Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не
    # подтверждает, что контейнер загружен или доступен серверу.

    # После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- После очистки Grab без явного назначения использует рюкзак. Положительный ID сам по себе не подтверждает, что контейнер загружен или доступен серверу.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
