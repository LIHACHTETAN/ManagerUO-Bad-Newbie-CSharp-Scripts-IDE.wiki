# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает сохранённую последнюю tile-цель.

## Точный синтаксис

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Параметры

- `index` — Необязательный Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Вне диапазона — 0. Без индекса возвращается строка всей записи.

## Возвращает

Без аргументов String "graphic X Y Z" с десятичными полями; с index — Integer одного поля. Отсутствующая/короткая запись дополняется нулями.

## Поведение

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.
- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. LastTile

Читает сохранённую последнюю tile-цель.

NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `NormalizeLastTile`.

#### 3. LastTile

Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

Без аргументов String "graphic X Y Z" с десятичными полями; с index — Integer одного поля. Отсутствующая/короткая запись дополняется нулями.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `LastTile`.

Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает сохранённую последнюю tile-цель.
#
# Без аргументов String "graphic X Y Z" с десятичными полями; с index — Integer одного поля.
# Отсутствующая/короткая запись дополняется нулями.

Sub Main()
    # Читает сохранённую последнюю tile-цель.

    # Читает сохранённую последнюю tile-цель.
    UO.Print(UO.LastTile())
End Sub
```

**Разбор параметров и выполнения:**

- Читает сохранённую последнюю tile-цель.

### Явный вариант

```vb
# Явный вариант
#
# Читает сохранённую последнюю tile-цель.
#
# Без аргументов String "graphic X Y Z" с десятичными полями; с index — Integer одного поля.
# Отсутствующая/короткая запись дополняется нулями.

Sub Main()
    # NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial.
    # Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

    # NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Разбор параметров и выполнения:**

- NormalizeLastTile дополняет недостающие поля до четырёх. Строка не содержит map/hue/serial. Значение 0 может означать настоящий graphic/координату либо отсутствие поля.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает сохранённую последнюю tile-цель.
#
# Без аргументов String "graphic X Y Z" с десятичными полями; с index — Integer одного поля.
# Отсутствующая/короткая запись дополняется нулями.

Sub Main()
    # Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку.
    # WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

    # Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Разбор параметров и выполнения:**

- Команда только читает сохранённую tile-цель; не создаёт target и не выбирает новую клетку. WaitTargetTile("lasttile") использует отдельную проверку наличия записи.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
