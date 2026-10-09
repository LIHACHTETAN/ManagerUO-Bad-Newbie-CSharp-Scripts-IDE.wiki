# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Декодує літерний запис EasyUO на підставі 26 з A=0.

## Точний синтаксис

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Параметри

- `EUO` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

## Повертає

Integer - отримане 32-бітне числове значення; це не hex-рядок.

## Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 біт. Порожній рядок та рядок без літер дають 0. Жодних об'єктів світу не шукає.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Декодує буквений запис EasyUO на підставі 26 з A=0. Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 біт. Порожній рядок та рядок без літер дають 0. Жодних об'єктів світу не шукає.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

Метод `DecodeEasyUoId` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `DecodeEasyUoId`.

Підсумок зовнішньої команди: Integer - отримане 32-бітове числове значення; це не hex-рядок.


## Приклади

### Однолітерне значення

```vb
# Однолітерне значення
#
# Декодує літерний запис EasyUO на підставі 26 з A=0.
#
# Integer - отримане 32-бітне числове значення; це не hex-рядок.

SUB Main()
    # B кодує число 1.

    # B кодує число 1.
    VAR value = UO.EUO2ID('B')
    UO.Print(CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- B кодує число 1.

### Небуквенні символи

```vb
# Небуквенні символи
#
# Декодує літерний запис EasyUO на підставі 26 з A=0.
#
# Integer - отримане 32-бітне числове значення; це не hex-рядок.

SUB Main()
    # Реєстр не важливий; дефіс та знак оклику пропускаються.

    # Реєстр не важливий; дефіс та знак оклику пропускаються.
    VAR value = UO.EUO2ID('b-!')
    UO.Print(CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

### Нульовий запис

```vb
# Нульовий запис
#
# Декодує літерний запис EasyUO на підставі 26 з A=0.
#
# Integer - отримане 32-бітне числове значення; це не hex-рядок.

SUB Main()
    # A кодує нуль; результат не означає знайдений об'єкт.

    # A кодує нуль; результат не означає знайдений об'єкт.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
