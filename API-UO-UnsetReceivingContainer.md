# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает сохранённый контейнер приёма.

## Точный синтаксис

```text
UO.UnsetReceivingContainer() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. UnsetReceivingContainer

Очищает сохранённый контейнер приёма.

UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UnsetReceivingContainer`.

Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Очищает сохранённый контейнер приёма.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Очищает сохранённый контейнер приёма.

    # Очищает сохранённый контейнер приёма.
    UO.UnsetReceivingContainer()
End Sub
```

**Разбор параметров и выполнения:**

- Очищает сохранённый контейнер приёма.

### Явный вариант

```vb
# Явный вариант
#
# Очищает сохранённый контейнер приёма.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного
    # назначения использует рюкзак. Предметы не переносятся.

    # UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Разбор параметров и выполнения:**

- UnsetReceivingContainer присваивает ReceivingContainer=0. Последующий Grab без явного назначения использует рюкзак. Предметы не переносятся.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Очищает сохранённый контейнер приёма.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой
    # команды нет.

    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Разбор параметров и выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
