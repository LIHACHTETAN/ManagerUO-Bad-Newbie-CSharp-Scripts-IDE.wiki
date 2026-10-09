# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Дозволяє ім'я здібності зброї або числовий рядок в ID каталогу клієнта.

## Точний синтаксис

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Параметри

- `abilityName` — String: ім'я AbilityData, ім'я enum Ability або десятковий ID. Прогалини/пунктуація видаляються при порівнянні імен, регістр не враховується.

## Повертає

Integer 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній нормалізований рядок або числовий ID поза каталогом.

## Поведінка

- ResolveClassicUOAbilityId спочатку розбирає десятковий int, потім порівнює нормалізовані імена каталогу та enum. Команда не активує здатність та не перевіряє відповідність поточній зброї.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetAbilityID

Дозволяє ім'я здібності зброї чи числову рядок у ID каталогу клієнта. У цій стадії викликаються `ResolveAbility`. ResolveClassicUOAbilityId спочатку розбирає десятковий int, потім порівнює нормалізовані імена каталогу та enum. Команда не активує здатність та не перевіряє відповідність поточній зброї.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetAbilityID`.

#### 2. ResolveAbility

Метод `ResolveAbility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

Метод `ResolveClassicUOAbilityId` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ResolveClassicUOAbilityId`.

Підсумок зовнішньої команди: Integer 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній нормалізований рядок або числовий ID поза каталогом.


## Приклади

### Дозволити ім'я

```vb
# Дозволити ім'я
#
# Дозволяє ім'я здібності зброї або числовий рядок в ID каталогу клієнта.
#
# Integer 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній
# нормалізований рядок або числовий ID поза каталогом.

SUB Main()
    # Число означає ID каталогу, а не застосування можливості.

    # Число означає ID каталогу, а не застосування можливості.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Пояснення параметрів і виконання:**

- Число означає ID каталогу, а не застосування можливості.

### Числовий рядок

```vb
# Числовий рядок
#
# Дозволяє ім'я здібності зброї або числовий рядок в ID каталогу клієнта.
#
# Integer 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній
# нормалізований рядок або числовий ID поза каталогом.

SUB Main()
    # Рядок 1 проходить числовий шлях резолвера.

    # Рядок 1 проходить числовий шлях резолвера.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок 1 проходить числовий шлях резолвера.

### Невідоме ім'я

```vb
# Невідоме ім'я
#
# Дозволяє ім'я здібності зброї або числовий рядок в ID каталогу клієнта.
#
# Integer 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній
# нормалізований рядок або числовий ID поза каталогом.

SUB Main()
    # Відсутня назва повертає 0.

    # Відсутня назва повертає 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Пояснення параметрів і виконання:**

- Відсутня назва повертає 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
