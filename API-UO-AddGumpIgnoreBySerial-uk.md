# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає serial gump до локального списку винятків, який використовується `UO.GetGumpInfo`.

## Точний синтаксис

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Параметри

- `Serial` — числовий serial gump, який повертає `UO.GetGumpInfo`.

## Повертає

`Unit`. Додавання serial не закриває вікно та не підтверджує його обробку сервером.

## Поведінка

- Список зберігається у стані поточного BASIC runtime. Якщо serial поточного gump збігається, наступний `UO.GetGumpInfo(index)` повертає порожній масив. Команда не закриває gump та не змінює список видимих ​​вікон. `UO.ClearGumpsIgnore()` очищає винятки і serial, і ID.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає serial gump до локального списку винятків, який використовується `UO.GetGumpInfo`. Читається чи змінюється стан `IgnoredGumpSerials`. Список зберігається у стані поточного BASIC runtime. Якщо serial поточного gump збігається, наступний `UO.GetGumpInfo(index)` повертає порожній масив. Команда не закриває gump та не змінює список видимих ​​вікон. `UO.ClearGumpsIgnore()` очищає винятки і serial, і ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди `Unit`. Додавання serial не закриває вікно та не підтверджує його обробку сервером.


## Приклади

### Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.

```vb
# Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.
#
# Додає serial gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання serial не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.

    # Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Пояснення параметрів і виконання:**

- Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.

### Передати serial із змінної.

```vb
# Передати serial із змінної.
#
# Додає serial gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання serial не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Передати serial із змінної.

    # Передати serial із змінної.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Пояснення параметрів і виконання:**

- Передати serial із змінної.

### Виключити два serial gump із видачі GetGumpInfo.

```vb
# Виключити два serial gump із видачі GetGumpInfo.
#
# Додає serial gump до локального списку винятків, який використовується `UO.GetGumpInfo`.
#
# `Unit`. Додавання serial не закриває вікно та не підтверджує його обробку сервером.

SUB Main()
    # Виключити два serial gump із видачі GetGumpInfo.

    # Виключити два serial gump із видачі GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Пояснення параметрів і виконання:**

- Виключити два serial gump із видачі GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
