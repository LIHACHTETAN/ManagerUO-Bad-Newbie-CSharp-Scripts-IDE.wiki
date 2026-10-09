# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Форматирует Integer как hexadecimal serial-строку.

## Точный синтаксис

```text
UO.Int2Hex(value:Any) -> String
```

## Параметры

- `value` — Integer либо числовой/hex-текст; Decimal усекается к нулю с проверкой переполнения. Не выполняется поиск алиаса объекта.

## Возвращает

String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено в дополнительном коде.

## Поведение

- NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.
- Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. Int2Hex

Форматирует Integer как hexadecimal serial-строку.

NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.

Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функция `ToInt`.

#### 3. ToHex

Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено в дополнительном коде.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функция `ToHex`.

Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Форматирует Integer как hexadecimal serial-строку.
#
# String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено
# в дополнительном коде.

Sub Main()
    # Форматирует Integer как hexadecimal serial-строку.

    # Форматирует Integer как hexadecimal serial-строку.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Разбор параметров и выполнения:**

- Форматирует Integer как hexadecimal serial-строку.

### Явный вариант

```vb
# Явный вариант
#
# Форматирует Integer как hexadecimal serial-строку.
#
# String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено
# в дополнительном коде.

Sub Main()
    # NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например
    # -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования
    # serial.

    # NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Разбор параметров и выполнения:**

- NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Форматирует Integer как hexadecimal serial-строку.
#
# String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено
# в дополнительном коде.

Sub Main()
    # Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists
    # отдельно.

    # Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Разбор параметров и выполнения:**

- Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
