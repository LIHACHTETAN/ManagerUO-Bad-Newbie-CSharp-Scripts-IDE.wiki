# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перетворює числове значення або числовий текст на Integer.

## Точний синтаксис

```text
UO.Hex2Int(value:Any) -> Integer
```

## Параметри

- `value` — Integer, Decimal, decimal-текст чи hex-текст з 0x. Пробіли по краях та знак допускаються. Рядки аліасів "self"/"lasttarget" тут не дозволяються.

## Повертає

Integer із 32 бітами; hex 0xFFFFFFFF дає -1. Decimal усікається до нуля з перевіркою діапазону. Array і Unit в NumberConversions.ToInt дають 0.

## Поведінка

- Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, тип, що не підтримується - InvalidCastException; Переповнення Decimal - помилка перетворення.
- Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. Hex2Int

Перетворює числове значення або числовий текст на Integer.

Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, тип, що не підтримується - InvalidCastException; Переповнення Decimal - помилка перетворення.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Hex2Int`.

#### 2. ToInt

Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, тип, що не підтримується - InvalidCastException; Переповнення Decimal - помилка перетворення.

Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функція `ToInt`.

#### 3. TryStr2Int

Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

Integer із 32 бітами; hex 0xFFFFFFFF дає -1. Decimal усікається до нуля з перевіркою діапазону. Array і Unit в NumberConversions.ToInt дають 0.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; функція `TryStr2Int`.

Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Перетворює числове значення або числовий текст на Integer.
#
# Integer із 32 бітами; hex 0xFFFFFFFF дає -1. Decimal усікається до нуля з перевіркою діапазону.
# Array і Unit в NumberConversions.ToInt дають 0.

Sub Main()
    # Перетворює числове значення або числовий текст на Integer.

    # Перетворює числове значення або числовий текст на Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Пояснення параметрів і виконання:**

- Перетворює числове значення або числовий текст на Integer.

### Явний варіант

```vb
# Явний варіант
#
# Перетворює числове значення або числовий текст на Integer.
#
# Integer із 32 бітами; hex 0xFFFFFFFF дає -1. Decimal усікається до нуля з перевіркою діапазону.
# Array і Unit в NumberConversions.ToInt дають 0.

Sub Main()
    # Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException,
    # непідтримуваний тип - InvalidCastException; Переповнення Decimal - помилка перетворення.

    # Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, тип, що не підтримується - InvalidCastException; Переповнення Decimal - помилка перетворення.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Пояснення параметрів і виконання:**

- Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, тип, що не підтримується - InvalidCastException; Переповнення Decimal - помилка перетворення.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Перетворює числове значення або числовий текст на Integer.
#
# Integer із 32 бітами; hex 0xFFFFFFFF дає -1. Decimal усікається до нуля з перевіркою діапазону.
# Array і Unit в NumberConversions.ToInt дають 0.

Sub Main()
    # Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

    # Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Пояснення параметрів і виконання:**

- Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
