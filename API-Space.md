# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Создаёт строку из обычных пробелов.

## Точный синтаксис

```text
Space(count:Integer) -> String
```

## Параметры

- `count` — Число пробелов U+0020. <=0 даёт пустую строку. Большие значения требуют соответствующего объёма памяти.

## Возвращает

String из count пробелов, либо пустая строка при count<=0. Это не пауза выполнения.

## Поведение

- Выполняется локально и не обращается к игровому серверу. Исходная строка не изменяется: результат нужно сохранить или передать дальше.
- Позиции и длины строк считаются в единицах UTF-16. Символ за пределами BMP, например emoji, занимает две единицы. Это не количество байтов UTF-8.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. Register

Создаёт строку из обычных пробелов. Выполняется локально и не обращается к игровому серверу. Исходная строка не изменяется: результат нужно сохранить или передать дальше. Позиции и длины строк считаются в единицах UTF-16. Символ за пределами BMP, например emoji, занимает две единицы. Это не количество байтов UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `Register`.

Итог внешней команды: String из count пробелов, либо пустая строка при count<=0. Это не пауза выполнения.


## Примеры

### Разделить подписи

```vb
# Разделить подписи
#
# Создаёт строку из обычных пробелов.
#
# String из count пробелов, либо пустая строка при count<=0. Это не пауза выполнения.

SUB Main()
    # count=3 вставляет три пробела между A и B.
    # Ожидаемый результат: строка A   B. В result сохраняется результат выражения; Print только
    # показывает его.

    # count=3 вставляет три пробела между A и B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- count=3 вставляет три пробела между A и B.
- Ожидаемый результат: строка A   B. В result сохраняется результат выражения; Print только показывает его.

### Проверить длину

```vb
# Проверить длину
#
# Создаёт строку из обычных пробелов.
#
# String из count пробелов, либо пустая строка при count<=0. Это не пауза выполнения.

SUB Main()
    # Пять пробелов занимают пять единиц UTF-16.
    # Ожидаемый результат: 5. В result сохраняется результат выражения; Print только показывает его.

    # Пять пробелов занимают пять единиц UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- Пять пробелов занимают пять единиц UTF-16.
- Ожидаемый результат: 5. В result сохраняется результат выражения; Print только показывает его.

### Нулевое количество

```vb
# Нулевое количество
#
# Создаёт строку из обычных пробелов.
#
# String из count пробелов, либо пустая строка при count<=0. Это не пауза выполнения.

SUB Main()
    # Ноль создаёт пустую строку.
    # Ожидаемый результат: 0. В result сохраняется результат выражения; Print только показывает его.

    # Ноль создаёт пустую строку.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- Ноль создаёт пустую строку.
- Ожидаемый результат: 0. В result сохраняется результат выражения; Print только показывает его.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
