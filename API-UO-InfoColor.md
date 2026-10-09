# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает известный hue объекта.

## Точный синтаксис

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Параметры

- `object` — Необязательный serial/алиас. Без аргумента — bridge.LastTarget, не self.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.
- Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно 0). Нулевой hue сам по себе не доказывает отсутствие объекта.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Печатает известный hue объекта.

ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetColor`.

Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно 0). Нулевой hue сам по себе не доказывает отсутствие объекта.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Печатает известный hue объекта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Печатает известный hue объекта.

    # Печатает известный hue объекта.
    UO.InfoColor()
End Sub
```

**Разбор параметров и выполнения:**

- Печатает известный hue объекта.

### Явный вариант

```vb
# Явный вариант
#
# Печатает известный hue объекта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через
    # SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает
    # hue.

    # ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.
    UO.InfoColor("self")
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Печатает известный hue объекта.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно
    # 0). Нулевой hue сам по себе не доказывает отсутствие объекта.

    # Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно 0). Нулевой hue сам по себе не доказывает отсутствие объекта.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно 0). Нулевой hue сам по себе не доказывает отсутствие объекта.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
