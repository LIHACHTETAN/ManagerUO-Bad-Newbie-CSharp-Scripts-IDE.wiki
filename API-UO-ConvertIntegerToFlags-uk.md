# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Розбирає числову маску tile flags масив імен перерахування TileFlag.

## Точний синтаксис

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Параметри

- `Group` — Integer: тільки 1 або 2 включають перетворення; будь-яке інше значення дає порожній масив.
- `Value` — Маска, яку Arg перетворює на знаковий 32-бітний Integer, потім bridge призводить до ulong. Для високих 64-бітових прапорів ця форма не зберігає повну маску.

## Повертає

Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає порожній масив.

## Поведінка

- Group 1 і 2 використовують один і той же Enum.GetValues<TileFlag>, а не різні каталоги. Це локальне перетворення маски; дані tiledata не запитуються.
- API-реєстрація використовує Any, але диспетчер Arg(1) передає int. Негативний int sign-extends при приведенні до ulong. GetTileFlags також повертає лише молодші 32 біта як signed Integer: ця сумісна пара не надає повний 64-бітний контракт tiledata.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Розбирає числову маску tile flags масив імен перерахування TileFlag. У цій стадії викликаються `ConvertTileFlags`. Group 1 і 2 використовують один і той же Enum.GetValues<TileFlag>, а не різні каталоги. Це локальне перетворення маски; дані tiledata не запитуються. API-реєстрація використовує Any, але диспетчер Arg(1) передає int. Негативний int sign-extends при приведенні до ulong. GetTileFlags також повертає лише молодші 32 біта як signed Integer: ця сумісна пара не надає повний 64-бітний контракт tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

Метод `ConvertTileFlags` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ConvertTileFlags`.

Підсумок зовнішньої команди: Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає порожній масив.


## Приклади

### Нульова маска

```vb
# Нульова маска
#
# Розбирає числову маску tile flags масив імен перерахування TileFlag.
#
# Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає
# порожній масив.

SUB Main()
    # Жоден ненульовий flag не присутній у масці 0.

    # Жоден ненульовий flag не присутній у масці 0.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Пояснення параметрів і виконання:**

- Жоден ненульовий flag не присутній у масці 0.

### Маска нижчого біта

```vb
# Маска нижчого біта
#
# Розбирає числову маску tile flags масив імен перерахування TileFlag.
#
# Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає
# порожній масив.

SUB Main()
    # Масив містить реальні імена TileFlag вибраної маски.

    # Масив містить реальні імена TileFlag вибраної маски.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Масив містить реальні імена TileFlag вибраної маски.

### Невірна група

```vb
# Невірна група
#
# Розбирає числову маску tile flags масив імен перерахування TileFlag.
#
# Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає
# порожній масив.

SUB Main()
    # Група 0 не прийнята цією командою та повертає порожній масив.

    # Група 0 не прийнята цією командою та повертає порожній масив.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Пояснення параметрів і виконання:**

- Група 0 не прийнята цією командою та повертає порожній масив.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
