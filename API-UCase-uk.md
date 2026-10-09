# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перекладає літери у верхній регістр.

## Точний синтаксис

```text
UCase(value:String) -> String
```

## Параметри

- `value` — Вихідний рядок; вихідна змінна не змінюється.

## Повертає

String – перетворений текст. Порожній рядок залишається порожнім. Зміна регістру використовує invariant Unicode-правила; Trim/LTrim/RTrim видаляють Unicode whitespace, зберігаючи пробіли всередині тексту.

## Поведінка

- Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі.
- Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. Register

Перекладає літери у верхній регістр. Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі. Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `Register`.

Підсумок зовнішньої команди: String – перетворений текст. Порожній рядок залишається порожнім. Зміна регістру використовує invariant-правила Unicode; Trim/LTrim/RTrim видаляють Unicode whitespace, зберігаючи пробіли всередині тексту.


## Приклади

### Перетворити текст

```vb
# Перетворити текст
#
# Перекладає літери у верхній регістр.
#
# String – перетворений текст. Порожній рядок залишається порожнім. Зміна регістру використовує
# invariant Unicode-правила; Trim/LTrim/RTrim видаляють Unicode whitespace, зберігаючи пробіли
# всередині тексту.

SUB Main()
    # value містить показаний вихідний текст.
    # Очікуваний результат: 'ABC'. У result зберігається результат виразу; Print тільки показує
    # його.

    # value містить показаний вихідний текст.
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- value містить показаний вихідний текст.
- Очікуваний результат: 'ABC'. У result зберігається результат виразу; Print тільки показує його.

### Обробити порожнє значення

```vb
# Обробити порожнє значення
#
# Перекладає літери у верхній регістр.
#
# String – перетворений текст. Порожній рядок залишається порожнім. Зміна регістру використовує
# invariant Unicode-правила; Trim/LTrim/RTrim видаляють Unicode whitespace, зберігаючи пробіли
# всередині тексту.

SUB Main()
    # Порожній рядок допустимий.
    # Очікуваний результат: порожній рядок. У result зберігається результат виразу; Print тільки
    # показує його.

    # Порожній рядок допустимий.
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній рядок допустимий.
- Очікуваний результат: порожній рядок. У result зберігається результат виразу; Print тільки показує його.

### Перевірити без зміни вихідної змінної

```vb
# Перевірити без зміни вихідної змінної
#
# Перекладає літери у верхній регістр.
#
# String – перетворений текст. Порожній рядок залишається порожнім. Зміна регістру використовує
# invariant Unicode-правила; Trim/LTrim/RTrim видаляють Unicode whitespace, зберігаючи пробіли
# всередині тексту.

SUB Main()
    # Порівнюється результат функції з очікуваним рядком, включаючи прогалини, що залишилися.
    # Очікуваний результат: 1. У result зберігається результат виразу; Print тільки показує його.

    # Порівнюється результат функції з очікуваним рядком, включаючи прогалини, що залишилися.
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- Порівнюється результат функції з очікуваним рядком, включаючи прогалини, що залишилися.
- Очікуваний результат: 1. У result зберігається результат виразу; Print тільки показує його.

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
