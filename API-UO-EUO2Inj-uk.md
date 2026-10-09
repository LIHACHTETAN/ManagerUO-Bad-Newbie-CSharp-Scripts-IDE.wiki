# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Декодує літерний запис EasyUO на підставі 26 з A=0.

## Точний синтаксис

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Параметри

- `easyValue` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

## Повертає

String - hex-рядок Injection отриманого serial.

## Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 біт. Порожній рядок та рядок без літер дають 0. Жодних об'єктів світу не шукає.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. EUO2Inj

Декодує буквений запис EasyUO на підставі 26 з A=0. Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 біт. Порожній рядок та рядок без літер дають 0. Жодних об'єктів світу не шукає.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `EUO2Inj`.

Підсумок зовнішньої команди: String - hex-рядок Injection отриманого serial.


## Приклади

### Однолітерне значення

```vb
# Однолітерне значення
#
# Декодує літерний запис EasyUO на підставі 26 з A=0.
#
# String - hex-рядок Injection отриманого serial.

SUB Main()
    # B кодує число 1.

    # B кодує число 1.
    VAR value = UO.EUO2Inj('B')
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
# String - hex-рядок Injection отриманого serial.

SUB Main()
    # Реєстр не важливий; дефіс та знак оклику пропускаються.

    # Реєстр не важливий; дефіс та знак оклику пропускаються.
    VAR value = UO.EUO2Inj('b-!')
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
# String - hex-рядок Injection отриманого serial.

SUB Main()
    # A кодує нуль; результат не означає знайдений об'єкт.

    # A кодує нуль; результат не означає знайдений об'єкт.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
