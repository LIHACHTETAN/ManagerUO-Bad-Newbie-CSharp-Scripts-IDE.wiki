# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає числовий ID gump до локального списку винятків, який використовується `UO.GetGumpInfo`.

## Точний синтаксис

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Параметри

- `ID` — числовий ID gump, який повертає `UO.GetGumpInfo`.

## Повертає

`Unit`. Додавання ID не закриває вікно та не підтверджує його обробку сервером.

## Поведінка

- Список зберігається у стані поточного BASIC runtime. Якщо ID поточного gump збігається, наступний `UO.GetGumpInfo(index)` повертає порожній масив. Команда не закриває gump та не змінює список видимих ​​вікон. `UO.ClearGumpsIgnore()` очищає винятки і ID, і serial.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає числовий ID gump до локального списку винятків, який використовується `UO.GetGumpInfo`. Читається чи змінюється стан `IgnoredGumpIds`. Список зберігається у стані поточного BASIC runtime. Якщо ID поточного gump збігається, наступний `UO.GetGumpInfo(index)` повертає порожній масив. Команда не закриває gump та не змінює список видимих ​​вікон. `UO.ClearGumpsIgnore()` очищає винятки і ID, і serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди `Unit`. Додавання ID не закриває вікно та не підтверджує його обробку сервером.


## Приклади

### Виключити gump із ID 123 з результату UO.GetGumpInfo.

```vb
# Виключити gump із ID 123 з результату UO.GetGumpInfo.
#
# Додає числовий ID gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання ID не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Виключити gump із ID 123 з результату UO.GetGumpInfo.

    # Виключити gump із ID 123 з результату UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Пояснення параметрів і виконання:**

- Виключити gump із ID 123 з результату UO.GetGumpInfo.

### Зберігати ID у змінній, перш ніж додати виняток.

```vb
# Зберігати ID у змінній, перш ніж додати виняток.
#
# Додає числовий ID gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання ID не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Зберігати ID у змінній, перш ніж додати виняток.

    # Зберігати ID у змінній, перш ніж додати виняток.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Пояснення параметрів і виконання:**

- Зберігати ID у змінній, перш ніж додати виняток.

### Додати декілька ID; кожен виняток діє на GetGumpInfo.

```vb
# Додати декілька ID; кожен виняток діє на GetGumpInfo.
#
# Додає числовий ID gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання ID не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Додати декілька ID; кожен виняток діє на GetGumpInfo.

    # Додати декілька ID; кожен виняток діє на GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Пояснення параметрів і виконання:**

- Додати декілька ID; кожен виняток діє на GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
