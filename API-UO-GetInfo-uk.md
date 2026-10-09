# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає ім'я персонажа для точного селектора character.

## Точний синтаксис

```text
UO.GetInfo(arg:String) -> String
```

## Параметри

- `arg` — String. Точне реєстрозалежне значення character викликає GetName("self"); будь-яке інше значення не розпізнається.

## Повертає

String - ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За відсутності персонажа ім'я може бути порожнім.

## Поведінка

- Порівняння StringComparison.Ordinal реєстрозалежно. Підтримується лише селектор character. Команда не надсилає мережевих запитів: вона читає ім'я з локальної моделі персонажа. Вікно FillInfoWindow керується окремо.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetInfo

Повертає ім'я персонажа для точного селектора character. Порівняння StringComparison.Ordinal реєстрозалежно. Підтримується лише селектор character. Команда не надсилає мережевих запитів: вона читає ім'я з локальної моделі персонажа. Вікно FillInfoWindow керується окремо.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetInfo`.

Підсумок зовнішньої команди: String – ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За відсутності персонажа ім'я може бути порожнім.


## Приклади

### Ім'я персонажа

```vb
# Ім'я персонажа
#
# Повертає ім'я персонажа для точного селектора character.
#
# String - ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За
# відсутності персонажа ім'я може бути порожнім.

SUB Main()
    # Точний літерал character читає self.

    # Точний літерал character читає self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Пояснення параметрів і виконання:**

- Точний літерал character читає self.

### Інший регістр

```vb
# Інший регістр
#
# Повертає ім'я персонажа для точного селектора character.
#
# String - ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За
# відсутності персонажа ім'я може бути порожнім.

SUB Main()
    # Character не збігається та повертає UNKNOWN.

    # Character не збігається та повертає UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Пояснення параметрів і виконання:**

- Character не збігається та повертає UNKNOWN.

### Невідомий селектор

```vb
# Невідомий селектор
#
# Повертає ім'я персонажа для точного селектора character.
#
# String - ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За
# відсутності персонажа ім'я може бути порожнім.

SUB Main()
    # profile не підтримується цією реалізацією.

    # profile не підтримується цією реалізацією.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Пояснення параметрів і виконання:**

- profile не підтримується цією реалізацією.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
