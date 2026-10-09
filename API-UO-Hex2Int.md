# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Преобразует числовое значение или числовой текст в Integer.

## Точный синтаксис

```text
UO.Hex2Int(value:Any) -> Integer
```

## Параметры

- `value` — Integer, Decimal, decimal-текст либо hex-текст с 0x. Пробелы по краям и знак допускаются. Строки алиасов "self"/"lasttarget" здесь не разрешаются.

## Возвращает

Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона. Array и Unit в NumberConversions.ToInt дают 0.

## Поведение

- Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.
- Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. Hex2Int

Преобразует числовое значение или числовой текст в Integer.

Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hex2Int`.

#### 2. ToInt

Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.

Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функция `ToInt`.

#### 3. TryStr2Int

Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона. Array и Unit в NumberConversions.ToInt дают 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функция `TryStr2Int`.

Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Преобразует числовое значение или числовой текст в Integer.
#
# Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона.
# Array и Unit в NumberConversions.ToInt дают 0.

Sub Main()
    # Преобразует числовое значение или числовой текст в Integer.

    # Преобразует числовое значение или числовой текст в Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Разбор параметров и выполнения:**

- Преобразует числовое значение или числовой текст в Integer.

### Явный вариант

```vb
# Явный вариант
#
# Преобразует числовое значение или числовой текст в Integer.
#
# Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона.
# Array и Unit в NumberConversions.ToInt дают 0.

Sub Main()
    # Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException,
    # неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.

    # Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Разбор параметров и выполнения:**

- Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Преобразует числовое значение или числовой текст в Integer.
#
# Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона.
# Array и Unit в NumberConversions.ToInt дают 0.

Sub Main()
    # Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

    # Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Разбор параметров и выполнения:**

- Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
