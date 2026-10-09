# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod.

## Точный синтаксис

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Параметры

- `numerator` — Знаковое целое int32 — делимое.
- `denominator` — Знаковое целое int32 — делитель. Ноль вызывает ошибку BASIC Mod cannot divide by zero.

## Возвращает

Integer — остаток. Знак ненулевого остатка совпадает со знаком делимого. Делитель -1 даёт 0, включая минимальный int32.

## Поведение

- Вычисляется локально, без ожидания ответа сервера.
- Decimal в этом языке хранится как double: возможна погрешность двоичной арифметики. Это не десятичный финансовый тип .NET decimal.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. BasicMod

Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod. Ветви ошибки выбрасывают NativeSubrutineException: условия приведены в коде. Вычисляется локально, без ожидания ответа сервера. Decimal в этом языке хранится как double: возможна погрешность двоичной арифметики. Это не десятичный финансовый тип .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `BasicMod`.

Итог внешней команды: Integer — остаток. Знак ненулевого остатка совпадает со знаком делимого. Делитель -1 даёт 0, включая минимальный int32.


## Примеры

### Остаток от деления

```vb
# Остаток от деления
#
# Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod.
#
# Integer — остаток. Знак ненулевого остатка совпадает со знаком делимого. Делитель -1 даёт 0,
# включая минимальный int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Ожидаемый результат: 2. value сохраняет возвращённое значение; Print только выводит его.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- numerator=17, denominator=5: 17=3*5+2.
- Ожидаемый результат: 2. value сохраняет возвращённое значение; Print только выводит его.

### Отрицательное делимое

```vb
# Отрицательное делимое
#
# Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod.
#
# Integer — остаток. Знак ненулевого остатка совпадает со знаком делимого. Делитель -1 даёт 0,
# включая минимальный int32.

SUB Main()
    # numerator=-17, denominator=5. Это остаток, а не всегда положительный modulo.
    # Ожидаемый результат: -2. value сохраняет возвращённое значение; Print только выводит его.

    # numerator=-17, denominator=5. Это остаток, а не всегда положительный modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- numerator=-17, denominator=5. Это остаток, а не всегда положительный modulo.
- Ожидаемый результат: -2. value сохраняет возвращённое значение; Print только выводит его.

### Выполнять действие раз в пять циклов

```vb
# Выполнять действие раз в пять циклов
#
# Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod.
#
# Integer — остаток. Знак ненулевого остатка совпадает со знаком делимого. Делитель -1 даёт 0,
# включая минимальный int32.

SUB Main()
    # numerator=i — номер итерации, denominator=5 — период.
    # Сообщения появляются при i=5 и i=10. Цикл конечный и ничего не перемещает в игре.

    # numerator=i — номер итерации, denominator=5 — период.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- numerator=i — номер итерации, denominator=5 — период.
- Сообщения появляются при i=5 и i=10. Цикл конечный и ничего не перемещает в игре.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
