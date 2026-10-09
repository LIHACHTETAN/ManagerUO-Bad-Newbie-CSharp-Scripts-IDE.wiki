# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Без повідомлення видаляє збережене ім'я із runtime Objects.

## Точний синтаксис

```text
UO.Forget(name:Any) -> Unit
```

## Параметри

- `name` — Ім'я запису, що перетворюється на String.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Гілка викликає state.Objects.Remove. На відміну від DeleteObject, ця форма не друкує підтвердження та не повідомляє про відсутнє ім'я. Об'єкт ігрового світу не видаляється.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Без повідомлення видаляє збережене ім'я із runtime Objects. Читається чи змінюється стан `Objects`. Гілка викликає state.Objects.Remove. На відміну від DeleteObject, ця форма не друкує підтвердження та не повідомляє про відсутнє ім'я. Об'єкт ігрового світу не видаляється.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Видалити тимчасове ім'я

```vb
# Видалити тимчасове ім'я
#
# Без повідомлення видаляє збережене ім'я із runtime Objects.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляється лише зв'язок імені з serial.

    # Видаляється лише зв'язок імені з serial.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляється лише зв'язок імені з serial.

### Відсутнє ім'я

```vb
# Відсутнє ім'я
#
# Без повідомлення видаляє збережене ім'я із runtime Objects.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Відсутнє ім'я не допускається.

    # Відсутнє ім'я не допускається.
    UO.Forget('missing-example-name')
END SUB
```

**Пояснення параметрів і виконання:**

- Відсутнє ім'я не допускається.

### Ім'я зі змінної

```vb
# Ім'я зі змінної
#
# Без повідомлення видаляє збережене ім'я із runtime Objects.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видалення відноситься до точного рядка name.

    # Видалення відноситься до точного рядка name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Пояснення параметрів і виконання:**

- Видалення відноситься до точного рядка name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
