# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает название и версию runtime продукта.

## Точный синтаксис

```text
UO.Version() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias выводит bridge.RuntimeProductName и bridge.RuntimeProductVersion через SystemMessage. Это строка в журнале, не возвращаемый номер версии.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Печатает название и версию runtime продукта.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Печатает название и версию runtime продукта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Печатает название и версию runtime продукта.

    # Печатает название и версию runtime продукта.
    UO.Version()
End Sub
```

**Разбор параметров и выполнения:**

- Печатает название и версию runtime продукта.

### Явный вариант

```vb
# Явный вариант
#
# Печатает название и версию runtime продукта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias выводит bridge.RuntimeProductName и bridge.RuntimeProductVersion
    # через SystemMessage. Это строка в журнале, не возвращаемый номер версии.

    # ExecuteLegacyManualAlias выводит bridge.RuntimeProductName и bridge.RuntimeProductVersion через SystemMessage. Это строка в журнале, не возвращаемый номер версии.
    UO.Version()
    UO.Help()
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias выводит bridge.RuntimeProductName и bridge.RuntimeProductVersion через SystemMessage. Это строка в журнале, не возвращаемый номер версии.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Печатает название и версию runtime продукта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой
    # команды нет.

    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Разбор параметров и выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
