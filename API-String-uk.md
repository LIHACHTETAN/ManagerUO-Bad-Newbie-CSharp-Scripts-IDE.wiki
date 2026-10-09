# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повторює один символ вказане число разів.

## Точний синтаксис

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Параметри

- `count` — Кількість повторень; <=0 дає порожній рядок. Дуже величезні числа вимагають багато пам'яті.
- `value` — Рядкова форма бере тільки першу одиницю UTF-16 із value, порожній рядок вибирає NUL. Числова форма обмежує characterCode діапазоном 0..65535; це один UTF-16 char, на відміну від Chr з повним Unicode-кодом.
- `characterCode` — Рядкова форма бере тільки першу одиницю UTF-16 із value, порожній рядок вибирає NUL. Числова форма обмежує characterCode діапазоном 0..65535; це один UTF-16 char, на відміну від Chr з повним Unicode-кодом.

## Повертає

String - count повторень одного char. Рядок "abc" повторює тільки "a", не весь текст. Для повного символу Unicode поза BMP ця команда не є заміною Chr.

## Поведінка

- Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі.
- Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. BasicString

Повторює один символ вказане число разів. Виконується локально та не звертається до ігрового сервера. Вихідний рядок не змінюється: результат потрібно зберегти чи передати далі. Позиції та довжини рядків рахуються в одиницях UTF-16. Символ поза BMP, наприклад emoji, займає дві одиниці. Це не кількість байтів UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicString`.

#### 2. BasicString

Метод `BasicString` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `BasicString`.

Підсумок зовнішньої команди: String - count повторень одного char. Рядок "abc" повторює тільки "a", не весь текст. Для повного символу Unicode поза BMP ця команда не є заміною Chr.


## Приклади

### Розділова лінія

```vb
# Розділова лінія
#
# Повторює один символ вказане число разів.
#
# String - count повторень одного char. Рядок "abc" повторює тільки "a", не весь текст. Для
# повного символу Unicode поза BMP ця команда не є заміною Chr.

SUB Main()
    # count=5, value="-".
    # Очікуваний результат: -----. У result зберігається результат виразу; Print тільки показує
    # його.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- count=5, value="-".
- Очікуваний результат: -----. У result зберігається результат виразу; Print тільки показує його.

### Числовий код символу

```vb
# Числовий код символу
#
# Повторює один символ вказане число разів.
#
# String - count повторень одного char. Рядок "abc" повторює тільки "a", не весь текст. Для
# повного символу Unicode поза BMP ця команда не є заміною Chr.

SUB Main()
    # characterCode=65 означає A, count=3.
    # Очікуваний результат: рядок AAA. У result зберігається результат виразу; Print тільки показує
    # його.

    # characterCode=65 означає A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- characterCode=65 означає A, count=3.
- Очікуваний результат: рядок AAA. У result зберігається результат виразу; Print тільки показує його.

### Рядок з кількох символів

```vb
# Рядок з кількох символів
#
# Повторює один символ вказане число разів.
#
# String - count повторень одного char. Рядок "abc" повторює тільки "a", не весь текст. Для
# повного символу Unicode поза BMP ця команда не є заміною Chr.

SUB Main()
    # Береться тільки перша одиниця UTF-16 із value.
    # Очікуваний результат: рядок aaa. У result зберігається результат виразу; Print тільки показує
    # його.

    # Береться тільки перша одиниця UTF-16 із value.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Пояснення параметрів і виконання:**

- Береться тільки перша одиниця UTF-16 із value.
- Очікуваний результат: рядок aaa. У result зберігається результат виразу; Print тільки показує його.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
