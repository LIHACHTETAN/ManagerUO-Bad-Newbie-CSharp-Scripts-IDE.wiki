# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Переводит буквы в верхний регистр.

## Точный синтаксис

```text
UCase(value:String) -> String
```

## Параметры

- `value` — Исходная строка; исходная переменная не изменяется.

## Возвращает

String — преобразованный текст. Пустая строка остаётся пустой. Изменение регистра использует invariant Unicode-правила; Trim/LTrim/RTrim удаляют Unicode whitespace, сохраняя пробелы внутри текста.

## Поведение

- Выполняется локально и не обращается к игровому серверу. Исходная строка не изменяется: результат нужно сохранить или передать дальше.
- Позиции и длины строк считаются в единицах UTF-16. Символ за пределами BMP, например emoji, занимает две единицы. Это не количество байтов UTF-8.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. Register

Переводит буквы в верхний регистр. Выполняется локально и не обращается к игровому серверу. Исходная строка не изменяется: результат нужно сохранить или передать дальше. Позиции и длины строк считаются в единицах UTF-16. Символ за пределами BMP, например emoji, занимает две единицы. Это не количество байтов UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функция `Register`.

Итог внешней команды: String — преобразованный текст. Пустая строка остаётся пустой. Изменение регистра использует invariant Unicode-правила; Trim/LTrim/RTrim удаляют Unicode whitespace, сохраняя пробелы внутри текста.


## Примеры

### Преобразовать текст

```vb
# Преобразовать текст
#
# Переводит буквы в верхний регистр.
#
# String — преобразованный текст. Пустая строка остаётся пустой. Изменение регистра использует
# invariant Unicode-правила; Trim/LTrim/RTrim удаляют Unicode whitespace, сохраняя пробелы
# внутри текста.

SUB Main()
    # value содержит показанный исходный текст.
    # Ожидаемый результат: 'ABC'. В result сохраняется результат выражения; Print только показывает
    # его.

    # value содержит показанный исходный текст.
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- value содержит показанный исходный текст.
- Ожидаемый результат: 'ABC'. В result сохраняется результат выражения; Print только показывает его.

### Обработать пустое значение

```vb
# Обработать пустое значение
#
# Переводит буквы в верхний регистр.
#
# String — преобразованный текст. Пустая строка остаётся пустой. Изменение регистра использует
# invariant Unicode-правила; Trim/LTrim/RTrim удаляют Unicode whitespace, сохраняя пробелы
# внутри текста.

SUB Main()
    # Пустая строка допустима.
    # Ожидаемый результат: пустая строка. В result сохраняется результат выражения; Print только
    # показывает его.

    # Пустая строка допустима.
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- Пустая строка допустима.
- Ожидаемый результат: пустая строка. В result сохраняется результат выражения; Print только показывает его.

### Проверить без изменения исходной переменной

```vb
# Проверить без изменения исходной переменной
#
# Переводит буквы в верхний регистр.
#
# String — преобразованный текст. Пустая строка остаётся пустой. Изменение регистра использует
# invariant Unicode-правила; Trim/LTrim/RTrim удаляют Unicode whitespace, сохраняя пробелы
# внутри текста.

SUB Main()
    # Сравнивается результат функции с ожидаемой строкой, включая оставшиеся пробелы.
    # Ожидаемый результат: 1. В result сохраняется результат выражения; Print только показывает его.

    # Сравнивается результат функции с ожидаемой строкой, включая оставшиеся пробелы.
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**Разбор параметров и выполнения:**

- Сравнивается результат функции с ожидаемой строкой, включая оставшиеся пробелы.
- Ожидаемый результат: 1. В result сохраняется результат выражения; Print только показывает его.

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
