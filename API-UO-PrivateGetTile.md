# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ищет первый graphic в заданном диапазоне в локальной клетке.

## Точный синтаксис

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Параметры

- `x` — Integer мировые координаты текущей карты.
- `y` — Integer мировые координаты текущей карты.
- `unknown` — Legacy-параметр Integer сохраняется в синтаксисе, но bridge его не использует.
- `minTile` — Integer включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.
- `maxTile` — Integer включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.

## Возвращает

String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена. Настоящий graphic=0 также имеет это представление.

## Поведение

- PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.
- Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. PrivateGetTile

Ищет первый graphic в заданном диапазоне в локальной клетке.

PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.

String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена. Настоящий graphic=0 также имеет это представление.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrivateGetTile`.

Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Ищет первый graphic в заданном диапазоне в локальной клетке.
#
# String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена.
# Настоящий graphic=0 также имеет это представление.

Sub Main()
    # Ищет первый graphic в заданном диапазоне в локальной клетке.

    # Ищет первый graphic в заданном диапазоне в локальной клетке.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Разбор параметров и выполнения:**

- Ищет первый graphic в заданном диапазоне в локальной клетке.

### Явный вариант

```vb
# Явный вариант
#
# Ищет первый graphic в заданном диапазоне в локальной клетке.
#
# String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена.
# Настоящий graphic=0 также имеет это представление.

Sub Main()
    # PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает
    # graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.

    # PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Разбор параметров и выполнения:**

- PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Ищет первый graphic в заданном диапазоне в локальной клетке.
#
# String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена.
# Настоящий graphic=0 также имеет это представление.

Sub Main()
    # Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте
    # GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

    # Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
