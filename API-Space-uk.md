# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Створює рядок із звичайних прогалин.

## Точний синтаксис

```text
Space(count:Integer) -> String
```

## Параметри

- `count` — Число пробілів U+0020. <=0 дає порожній рядок. Великі значення потребують відповідного обсягу пам'яті.

## Повертає

String з count пробілів, або порожній рядок при count<=0. Це не пауза виконання.

## Поведінка

- Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі.
- Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. Register

Створює рядок із звичайних прогалин. Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі. Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `Register`.

Підсумок зовнішньої команди: String із count пробілів, або порожній рядок при count<=0. Це не пауза виконання.


## Приклади

### Розділити підписи

```vb
# Розділити підписи
#
# Створює рядок із звичайних прогалин.
#
# String з count пробілів, або порожній рядок при count<=0. Це не пауза виконання.

SUB Main()
    # count=3 вставляє три пробіли між A та B.
    # Очікуваний результат: рядок A B. У result зберігається результат виразу; Print тільки показує
    # його.

    # count=3 вставляє три пробіли між A та B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- count=3 вставляє три пробіли між A та B.
- Очікуваний результат: рядок A B. У result зберігається результат виразу; Print тільки показує його.

### Перевірити довжину

```vb
# Перевірити довжину
#
# Створює рядок із звичайних прогалин.
#
# String з count пробілів, або порожній рядок при count<=0. Це не пауза виконання.

SUB Main()
    # П'ять пропусків займають п'ять одиниць UTF-16.
    # Очікуваний результат: 5. У result зберігається результат виразу; Print тільки показує його.

    # П'ять пропусків займають п'ять одиниць UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- П'ять пропусків займають п'ять одиниць UTF-16.
- Очікуваний результат: 5. У result зберігається результат виразу; Print тільки показує його.

### Нульова кількість

```vb
# Нульова кількість
#
# Створює рядок із звичайних прогалин.
#
# String з count пробілів, або порожній рядок при count<=0. Це не пауза виконання.

SUB Main()
    # Нуль створює порожній рядок.
    # Очікуваний результат: 0. У result зберігається результат виразу; Print тільки показує його.

    # Нуль створює порожній рядок.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- Нуль створює порожній рядок.
- Очікуваний результат: 0. У result зберігається результат виразу; Print тільки показує його.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
