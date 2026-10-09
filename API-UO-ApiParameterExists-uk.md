# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє реєстрацію значення runtime або іменованого об’єкта.

## Точний синтаксис

```text
UO.ApiParameterExists(name:String) -> Integer
```

## Параметри

- `name` — Обов’язкова String: точне зареєстроване ім’я, не вираз виклику. Регістр і крайові пробіли неважливі; UO. не додається. Порожнє чи невідоме ім’я дає 0. Власні процедури не враховуються.

## Повертає

Integer 1 за наявності реєстрації, інакше 0. Можна порівнювати з TRUE/FALSE або 1/0. Це не підтверджує ігровий об’єкт, успіх дії чи дозвіл сервера.

## Поведінка

- Регістр імен неважливий. InjectionApi реєструє Basic без префікса, InjectionApiUO — ігрові виклики з UO. Для старого короткого виклику аналізатор видає SC005 і підказує зареєстровану заміну UO.; автоматичного виконання старої форми немає. Значення характеристик теж потребують UO. ApiNameExists, ApiSignatureExists, ApiParameterExists прибирають крайові пробіли та перевіряють точне зареєстроване ім’я без додавання префікса. Це метадані, не стан сервера. Оператор рефлексії VB.NET GetType(TypeName) не реалізовано.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ApiParameterExists

Перевіряє реєстрацію значення runtime чи іменованого об'єкта. Реєстр імен не важливий. InjectionApi реєструє бібліотеку Basic без префіксу, InjectionApiUO - ігрові виклики з UO. За старого короткого виклику аналізатор видає SC005 і підказує зареєстровану заміну UO.; прихованого виконання старого дзвінка немає. Значення параметрів персонажа теж вимагають UO. ApiNameExists, ApiSignatureExists та ApiParameterExists прибирають пробіли по краях та перевіряють точне зареєстроване ім'я, не дописуючи префікс. Це перевірка метаданих, не стану сервера. Оператор рефлексії VB.NET GetType (TypeName) в двигуні не реалізований.

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ApiParameterExists`.

Результат зовнішньої команди: Integer 1, якщо реєстрація існує, інакше 0. Допустимі порівняння з TRUE/FALSE або 1/0. Результат не підтверджує існування ігрового об'єкта, успіху дії або дозвіл сервера.


## Приклади

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# Перевіряє реєстрацію значення runtime або іменованого об’єкта.
#
# Integer 1 за наявності реєстрації, інакше 0. Можна порівнювати з TRUE/FALSE або 1/0. Це не
# підтверджує ігровий об’єкт, успіх дії чи дозвіл сервера.

SUB Main()
    # Перший приклад перевіряє явне ігрове ім’я UO. та повертає 1. Точне ім’я й потрібну кількість
    # аргументів видно у виклику.

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**Пояснення параметрів і виконання:**

- Перший приклад перевіряє явне ігрове ім’я UO. та повертає 1. Точне ім’я й потрібну кількість аргументів видно у виклику.

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# Перевіряє реєстрацію значення runtime або іменованого об’єкта.
#
# Integer 1 за наявності реєстрації, інакше 0. Можна порівнювати з TRUE/FALSE або 1/0. Це не
# підтверджує ігровий об’єкт, успіх дії чи дозвіл сервера.

SUB Main()
    # Другий приклад перевіряє Basic або селектор. Int(value) існує, Int() — ні; backpack є
    # селектором. Результат 1 або "1:0" відповідно до викликів.

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**Пояснення параметрів і виконання:**

- Другий приклад перевіряє Basic або селектор. Int(value) існує, Int() — ні; backpack є селектором. Результат 1 або "1:0" відповідно до викликів.

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# Перевіряє реєстрацію значення runtime або іменованого об’єкта.
#
# Integer 1 за наявності реєстрації, інакше 0. Можна порівнювати з TRUE/FALSE або 1/0. Це не
# підтверджує ігровий об’єкт, успіх дії чи дозвіл сервера.

SUB Main()
    # Третій приклад містить повну допоміжну функцію. Видалену коротку форму чи непідтримувану
    # арність зіставлено з доступною формою. name, first, second, count передають імена/кількість
    # незмінно. Результат 0 для викликів та "0:1" для значень.

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**Пояснення параметрів і виконання:**

- Третій приклад містить повну допоміжну функцію. Видалену коротку форму чи непідтримувану арність зіставлено з доступною формою. name, first, second, count передають імена/кількість незмінно. Результат 0 для викликів та "0:1" для значень.

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
