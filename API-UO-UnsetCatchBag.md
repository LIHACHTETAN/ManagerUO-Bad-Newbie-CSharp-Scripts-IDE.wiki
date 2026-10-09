# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает контейнер приёма для Grab.

## Точный синтаксис

```text
UO.UnsetCatchBag() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Очищает контейнер приёма для Grab.

ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UnsetReceivingContainer`.

Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Очищает контейнер приёма для Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Очищает контейнер приёма для Grab.

    # Очищает контейнер приёма для Grab.
    UO.UnsetCatchBag()
End Sub
```

**Разбор параметров и выполнения:**

- Очищает контейнер приёма для Grab.

### Явный вариант

```vb
# Явный вариант
#
# Очищает контейнер приёма для Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает
    # ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.

    # ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает UnsetReceivingContainer; bridge присваивает ReceivingContainer=0. Последующий Grab использует рюкзак. Это не удаление сумки.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Очищает контейнер приёма для Grab.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой
    # команды нет.

    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Разбор параметров и выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
