# false

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

`FALSE` — логическое значение, представленное Integer 0 в этом BASIC.

## Точный синтаксис

```text
false -> Integer (runtime value; read without parentheses)
```

## Параметры

Параметров нет.

## Возвращает

Integer 0. Это встроенное значение, не вызываемая UO-команда. Читается без скобок.

## Поведение

- TRUE и FALSE соответствуют 1 и 0 для логических результатов. Для команд с документированным результатом 1/0 можно сравнить result = TRUE или result = 1.
- Не переносите это правило на ID, количество, слой или код состояния. Например ID=12345 — найденный объект, но ID=TRUE сравнивает именно с 1 и даст false.
- IF result THEN проверяет истинность результата; result = TRUE проверяет равенство единице. Это разные проверки для чисел, отличных от 0 и 1.
- Не переопределяйте имена true/false в скрипте. Строки "true" и "false" являются строками; кавычки не создают логическое значение.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. Register

В реестре BASIC true и false объявлены как читаемые значения.

Getter возвращает Integer 0; отдельный игровой вызов не выполняется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `Register`.

Конкретный смысл возвращаемого числа всегда определяется контрактом вызываемой команды.


## Примеры

### Использовать флаг в условии

```vb
SUB Main()
    # Переменная ready содержит Integer 0.
    VAR ready = FALSE
    IF ready = TRUE THEN
        UO.Print("Enabled")
    ELSE
        UO.Print("Disabled")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Присваивание FALSE задаёт 0. Равенство TRUE сравнивает с 1.

### Сравнить логический результат API

```vb
SUB Main()
    VAR exists = UO.IsObjectExists(self)
    # Для IsObjectExists документированы именно 1 и 0.
    IF exists = TRUE THEN
        UO.Print("Self exists")
    END IF
    IF exists = FALSE THEN
        UO.Print("No loaded self")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Здесь TRUE/FALSE подходят, потому что IsObjectExists возвращает логический результат, а не serial.

### Не путать ID и количество с логическим флагом

```vb
SUB Main()
    VAR count = 5
    # Проверяем смысл числа, а не count = TRUE.
    VAR hasItems = count > 0
    IF hasItems = TRUE THEN
        UO.Print("Count is positive: " + CStr(count))
    END IF
    VAR id = lasttarget
    IF id <> 0 THEN
        UO.Print("Selected ID: " + CStr(id))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- count > 0 создаёт логический результат 1/0. Для serial используется id <> 0: совпадение ID с единицей не требуется.

---

[ru](API-false)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
