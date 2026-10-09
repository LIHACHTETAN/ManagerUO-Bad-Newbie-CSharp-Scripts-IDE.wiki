# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Форматує Integer як hexadecimal serial-рядок.

## Точний синтаксис

```text
UO.Int2Hex(value:Any) -> String
```

## Параметри

- `value` — Integer чи числовий/hex-текст; Decimal усікається до нуля з перевіркою переповнення. Не виконується пошук аліасу об'єкта.

## Повертає

String "0xXXXXXXXX": вісім hex-цифр, всі 32 бита Integer. Негативне значення представлено додатковому коді.

## Поведінка

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад, -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не є перевіркою існування serial.
- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. Int2Hex

Форматує Integer як hexadecimal serial-рядок.

NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад, -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не є перевіркою існування serial.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад, -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не є перевіркою існування serial.

Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функція `ToInt`.

#### 3. ToHex

Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

String "0xXXXXXXXX": вісім hex-цифр, всі 32 бита Integer. Негативне значення представлено додатковому коді.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функція `ToHex`.

Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Форматує Integer як hexadecimal serial-рядок.
#
# String "0xXXXXXXXX": вісім hex-цифр, всі 32 бита Integer. Негативне значення представлене
# у додатковому коді.

Sub Main()
    # Форматує Integer як hexadecimal serial-рядок.

    # Форматує Integer як hexadecimal serial-рядок.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Пояснення параметрів і виконання:**

- Форматує Integer як hexadecimal serial-рядок.

### Явний варіант

```vb
# Явний варіант
#
# Форматує Integer як hexadecimal serial-рядок.
#
# String "0xXXXXXXXX": вісім hex-цифр, всі 32 бита Integer. Негативне значення представлене
# у додатковому коді.

Sub Main()
    # NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад
    # -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не перевірка існування
    # serial.

    # NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад, -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не є перевіркою існування serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Пояснення параметрів і виконання:**

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад, -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не є перевіркою існування serial.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Форматує Integer як hexadecimal serial-рядок.
#
# String "0xXXXXXXXX": вісім hex-цифр, всі 32 бита Integer. Негативне значення представлене
# у додатковому коді.

Sub Main()
    # Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists
    # окремо.

    # Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Пояснення параметрів і виконання:**

- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
