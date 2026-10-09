# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає псевдовипадковий дріб з керуванням послідовністю.

## Точний синтаксис

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Параметри

- `seedMode` — Необов'язкове число. >0 або відсутність - наступне число; 0 - повтор останнього (при першому виклик створює його); <0 - заново ініціалізує послідовність за цим значенням і повертає її перше число.

## Повертає

Decimal в напівінтервалі [0,1): 0 допустимо, 1 не повертається. Це не випадкове ціле. Послідовність належить поточному runtime та не призначена для криптографії.

## Поведінка

- Негативне значення щоразу скидає генератор. Для продовження після Rnd(-123) викликайте Rnd() або Rnd(1), а не знову Rnd(-123).
- Для цілих чисел у включному діапазоні використовуйте Random(min,max).

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. BasicRnd

Повертає псевдовипадковий дріб з керуванням послідовністю. Негативне значення щоразу скидає генератор. Для продовження після Rnd(-123) викликайте Rnd() або Rnd(1), а не знову Rnd(-123). Для цілих чисел у включному діапазоні використовуйте Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicRnd`.

#### 2. BasicRnd

Метод `BasicRnd` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicRnd`.

#### 3. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `Register`.

#### 4. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `Register`.

Підсумок зовнішньої команди: Decimal у напівінтервалі [0,1): 0 допустимо, 1 не повертається. Це не випадкове ціле. Послідовність належить поточному runtime та не призначена для криптографії.


## Приклади

### Новий випадковий дріб

```vb
# Новий випадковий дріб
#
# Повертає псевдовипадковий дріб з керуванням послідовністю.
#
# Decimal в напівінтервалі [0,1): 0 допустимо, 1 не повертається. Це не випадкове ціле.
# Послідовність належить поточному runtime та не призначена для криптографії.

SUB Main()
    # Аргументів немає: береться наступний елемент послідовності.
    # Результат не менший за 0 і строго менший за 1.

    # Аргументів немає: береться наступний елемент послідовності.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає: береться наступний елемент послідовності.
- Результат не менший за 0 і строго менший за 1.

### Повторити останній результат

```vb
# Повторити останній результат
#
# Повертає псевдовипадковий дріб з керуванням послідовністю.
#
# Decimal в напівінтервалі [0,1): 0 допустимо, 1 не повертається. Це не випадкове ціле.
# Послідовність належить поточному runtime та не призначена для криптографії.

SUB Main()
    # seedMode=0 повторює вже створений результат.
    # Порівняння дасть 1, якщо між цими рядками не було іншого виклику Rnd у тому самому runtime.

    # seedMode=0 повторює вже створений результат.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Пояснення параметрів і виконання:**

- seedMode=0 повторює вже створений результат.
- Порівняння дасть 1, якщо між цими рядками не було іншого виклику Rnd у тому самому runtime.

### Відтворювана послідовність

```vb
# Відтворювана послідовність
#
# Повертає псевдовипадковий дріб з керуванням послідовністю.
#
# Decimal в напівінтервалі [0,1): 0 допустимо, 1 не повертається. Це не випадкове ціле.
# Послідовність належить поточному runtime та не призначена для криптографії.

SUB Main()
    # -123 скидає послідовність; виклик без аргументу продовжує її.
    # Перше та repeated збігатимуться. Повторне скидання не видає second.

    # -123 скидає послідовність; виклик без аргументу продовжує її.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Пояснення параметрів і виконання:**

- -123 скидає послідовність; виклик без аргументу продовжує її.
- Перше та repeated збігатимуться. Повторне скидання не видає second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
