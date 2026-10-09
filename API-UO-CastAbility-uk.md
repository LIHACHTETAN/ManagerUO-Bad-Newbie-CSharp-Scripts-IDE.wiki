# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної здатності знімає вибір.

## Точний синтаксис

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Параметри

- `abilityName` — Назва здібності або числовий рядок, що дозволяється ResolveClassicUOAbilityId; невідоме значення дає 0.
- `abilityId` — Integer від 1 до довжини каталогу AbilityData.Abilities; здатність має збігатися з primary або secondary поточного персонажа.

## Повертає

Integer 1 - клієнт викликав поточну primary/secondary здатність; 0 - немає персонажа, невідомий ID або здатність не відповідає поточній зброї.

## Поведінка

- 1 описує прийняття клієнтського запиту, а чи не успішний удар чи списання ресурсів сервером. ID, що не є поточною primary/secondary здатністю, повертає 0 навіть якщо є в каталозі.
- GameActions.UsePrimaryAbility/UseSecondaryAbility перевіряють біт 0x80. При вимкненому биті знімають інший вибір та відправляють обрану здатність; при ввімкненому відправляють ID 0 для відключення. Потім перемикають біт. Повернення 1 підтверджує виклик цієї клієнтської гілки, включаючи вимкнення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. UseAbility

Активує обрану здатність поточної зброї; обидві форми використовують той самий UseAbility, що UO.UseAbility. У цій стадії викликаються `ResolveAbility`, `UseAbility`. 1 описує прийняття клієнтського запиту, а чи не успішний удар чи списання ресурсів сервером. ID, який не є поточною primary/secondary здатністю, повертає 0 навіть якщо є в каталозі.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UseAbility`.

#### 2. UseAbility

Метод `UseAbility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `UseAbility`.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UseAbility`.

#### 3. ResolveAbility

Метод `ResolveAbility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ResolveAbility`.

#### 4. UseAbility

Метод `UseAbility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseAbility`.

#### 5. ResolveClassicUOAbilityId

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

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility перевіряють біт 0x80. При вимкненому биті знімають інший вибір та відправляють обрану здатність; при ввімкненому відправляють ID 0 для відключення. Потім перемикають біт. Повернення 1 підтверджує виклик цієї клієнтської гілки, включаючи вимкнення.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility перевіряють біт 0x80. При вимкненому биті знімають інший вибір та відправляють обрану здатність; при ввімкненому відправляють ID 0 для відключення. Потім перемикають біт. Повернення 1 підтверджує виклик цієї клієнтської гілки, включаючи вимкнення.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `UseSecondaryAbility`.

Підсумок зовнішньої команди: Integer 1 - клієнт викликав поточну primary/secondary здатність; 0 - немає персонажа, невідомий ID або здатність не відповідає поточній зброї.


## Приклади

### Дозволити ім'я здібності

```vb
# Дозволити ім'я здібності
#
# Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної
# здатності знімає вибір.
#
# Integer 1 - клієнт викликав поточну primary/secondary здатність; 0 - немає персонажа,
# невідомий ID або здатність не відповідає поточній зброї.

SUB Main()
    # Наявність у каталозі окремо від відповідності зброї.

    # Наявність у каталозі окремо від відповідності зброї.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Наявність у каталозі окремо від відповідності зброї.

### Виклик на ім'я

```vb
# Виклик на ім'я
#
# Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної
# здатності знімає вибір.
#
# Integer 1 - клієнт викликав поточну primary/secondary здатність; 0 - немає персонажа,
# невідомий ID або здатність не відповідає поточній зброї.

SUB Main()
    # Ім'я дозволяється у ID та перевіряється проти поточної зброї.

    # Ім'я дозволяється у ID та перевіряється проти поточної зброї.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Пояснення параметрів і виконання:**

- Ім'я дозволяється у ID та перевіряється проти поточної зброї.

### Невірний ID

```vb
# Невірний ID
#
# Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної
# здатності знімає вибір.
#
# Integer 1 - клієнт викликав поточну primary/secondary здатність; 0 - немає персонажа,
# невідомий ID або здатність не відповідає поточній зброї.

SUB Main()
    # Нуль знаходиться поза каталогом та повертає 0 без активації.

    # Нуль знаходиться поза каталогом та повертає 0 без активації.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Пояснення параметрів і виконання:**

- Нуль знаходиться поза каталогом та повертає 0 без активації.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
