# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.

## Точний синтаксис

```text
UO.DropHere(object:Any) -> Integer
```

## Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.

## Повертає

Integer 1 - запит перенесення прийнятий клієнтом; 0 – не виконаний. Це не є serial і не підтвердження сервера.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Зареєстровано форму рівно з одним аргументом. Для частини стека використовуйте Drop(item,count) або MoveItem.
- X/Y/Z беруться у персонажа під час виклику. Попередній DragItem не потрібний.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Переносить весь вказаний предмет/стек на землю у поточну точку персонажа. Зареєстровано форму рівно з одним аргументом. Для частини стека використовуйте Drop(item,count) або MoveItem. X/Y/Z беруться у персонажа під час виклику. Попередній DragItem не потрібний.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Підсумок зовнішньої команди: Integer 1 – запит перенесення прийнятий клієнтом; 0 – не виконаний. Це не є serial і не підтвердження сервера.


## Приклади

### Кинути відомий предмет

```vb
# Кинути відомий предмет
#
# Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.
#
# Integer 1 - запит перенесення прийнятий клієнтом; 0 – не виконаний. Це не є serial і не
# підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # object - serial, замініть реальним.
    # Весь стек переноситься під персонажа.

    # object - serial, замініть реальним.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Пояснення параметрів і виконання:**

- object - serial, замініть реальним.
- Весь стек переноситься під персонажа.

### Використовувати збережене ім'я

```vb
# Використовувати збережене ім'я
#
# Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.
#
# Integer 1 - запит перенесення прийнятий клієнтом; 0 – не виконаний. Це не є serial і не
# підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # loot встановлено через AddObject.
    # Exists перевіряє доступність, а не дозвіл сервера на перенесення.

    # loot встановлено через AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- loot встановлено через AddObject.
- Exists перевіряє доступність, а не дозвіл сервера на перенесення.

### Обробити відмову клієнта

```vb
# Обробити відмову клієнта
#
# Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.
#
# Integer 1 - запит перенесення прийнятий клієнтом; 0 – не виконаний. Це не є serial і не
# підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # ok — Integer 1/0.
    # Для підтвердження серверного результату окремо перевіряйте положення та контейнер предмета.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ok — Integer 1/0.
- Для підтвердження серверного результату окремо перевіряйте положення та контейнер предмета.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
