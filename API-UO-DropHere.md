# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Переносит весь указанный предмет/стек на землю в текущую точку персонажа.

## Точный синтаксис

```text
UO.DropHere(object:Any) -> Integer
```

## Параметры

- `object` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.

## Возвращает

Integer 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение сервера.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Зарегистрирована форма ровно с одним аргументом. Для части стека используйте Drop(item,count) либо MoveItem.
- X/Y/Z берутся у персонажа во время вызова. Предварительный DragItem не требуется.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Переносит весь указанный предмет/стек на землю в текущую точку персонажа. Зарегистрирована форма ровно с одним аргументом. Для части стека используйте Drop(item,count) либо MoveItem. X/Y/Z берутся у персонажа во время вызова. Предварительный DragItem не требуется.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Итог внешней команды: Integer 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение сервера.


## Примеры

### Бросить известный предмет

```vb
# Бросить известный предмет
#
# Переносит весь указанный предмет/стек на землю в текущую точку персонажа.
#
# Integer 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение
# сервера.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # object — serial, замените реальным.
    # Весь стек переносится под персонажа.

    # object — serial, замените реальным.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Разбор параметров и выполнения:**

- object — serial, замените реальным.
- Весь стек переносится под персонажа.

### Использовать сохранённое имя

```vb
# Использовать сохранённое имя
#
# Переносит весь указанный предмет/стек на землю в текущую точку персонажа.
#
# Integer 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение
# сервера.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # loot задан через AddObject.
    # Exists проверяет доступность, а не разрешение сервера на перенос.

    # loot задан через AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- loot задан через AddObject.
- Exists проверяет доступность, а не разрешение сервера на перенос.

### Обработать отказ клиента

```vb
# Обработать отказ клиента
#
# Переносит весь указанный предмет/стек на землю в текущую точку персонажа.
#
# Integer 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение
# сервера.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # ok — Integer 1/0.
    # Для подтверждения серверного результата отдельно проверяйте положение и контейнер предмета.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- ok — Integer 1/0.
- Для подтверждения серверного результата отдельно проверяйте положение и контейнер предмета.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
