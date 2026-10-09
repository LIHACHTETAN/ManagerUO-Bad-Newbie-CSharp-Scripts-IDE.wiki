# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Обчислює залишок цілого розподілу. У BASIC також використовується оператор Mod.

## Точний синтаксис

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Параметри

- `numerator` — Знакове ціле int32 - ділене.
- `denominator` — Знакове ціле int32 - дільник. Нуль викликає помилку BASIC Mod cannot divide by zero.

## Повертає

Integer - залишок. Знак ненульового залишку збігається зі знаком діленого. Дільник -1 дає 0, включаючи мінімальний int32.

## Поведінка

- Обчислюється локально, без очікування відповіді сервера.
- Decimal у цій мові зберігається як double: можлива похибка двійкової арифметики. Це не десятковий фінансовий тип .NET decimal.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. BasicMod

Обчислює залишок цілісного поділу. У BASIC також використовується оператор Mod. Гілки помилки викидають NativeSubrutineException: умови наведені у коді. Обчислюється локально, без очікування відповіді сервера. Decimal у цій мові зберігається як double: можлива похибка двійкової арифметики. Це не десятковий фінансовий тип .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicMod`.

Підсумок зовнішньої команди: Integer – залишок. Знак ненульового залишку збігається зі знаком діленого. Дільник -1 дає 0, включаючи мінімальний int32.


## Приклади

### Залишок від розподілу

```vb
# Залишок від розподілу
#
# Обчислює залишок цілого розподілу. У BASIC також використовується оператор Mod.
#
# Integer - залишок. Знак ненульового залишку збігається зі знаком діленого. Дільник -1 дає 0,
# включаючи мінімальний int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Очікуваний результат: 2. value зберігає повернене значення; Print тільки виводить його.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- numerator=17, denominator=5: 17=3*5+2.
- Очікуваний результат: 2. value зберігає повернене значення; Print тільки виводить його.

### Негативне ділене

```vb
# Негативне ділене
#
# Обчислює залишок цілого розподілу. У BASIC також використовується оператор Mod.
#
# Integer - залишок. Знак ненульового залишку збігається зі знаком діленого. Дільник -1 дає 0,
# включаючи мінімальний int32.

SUB Main()
    # numerator=-17, denominator=5. Це залишок, а чи не завжди позитивний modulo.
    # Очікуваний результат: -2. value зберігає повернене значення; Print тільки виводить його.

    # numerator=-17, denominator=5. Це залишок, а чи не завжди позитивний modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- numerator=-17, denominator=5. Це залишок, а чи не завжди позитивний modulo.
- Очікуваний результат: -2. value зберігає повернене значення; Print тільки виводить його.

### Виконувати дію разів на п'ять циклів

```vb
# Виконувати дію разів на п'ять циклів
#
# Обчислює залишок цілого розподілу. У BASIC також використовується оператор Mod.
#
# Integer - залишок. Знак ненульового залишку збігається зі знаком діленого. Дільник -1 дає 0,
# включаючи мінімальний int32.

SUB Main()
    # numerator = i - номер ітерації, denominator = 5 - період.
    # Повідомлення з'являються за i=5 та i=10. Цикл кінцевий та нічого не переміщає у грі.

    # numerator = i - номер ітерації, denominator = 5 - період.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- numerator = i - номер ітерації, denominator = 5 - період.
- Повідомлення з'являються за i=5 та i=10. Цикл кінцевий та нічого не переміщає у грі.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
