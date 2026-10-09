# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Виконує пошук та підсумовує одиниці знайдених предметів.

## Точний синтаксис

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` — Hue предмет; -1 або 0xFFFF – будь-який колір. У Count(type) та CountGround(type) за замовчуванням -1.
- `Color` — Hue предмет; -1 або 0xFFFF – будь-який колір. У Count(type) та CountGround(type) за замовчуванням -1.
- `container` — У Count(type,color,container): my або числовий -1 - всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial - вміст вказаного контейнера рекурсивно; UO.Ground(), явні 0/"0", ground або 1 – предмети та Mobile на землі. У CountEx числовий -1 та 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial перед викликом: явний нуль вибирає землю, а не відсутній контейнер.
- `Container` — У Count(type,color,container): my або числовий -1 - всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial - вміст вказаного контейнера рекурсивно; UO.Ground(), явні 0/"0", ground або 1 – предмети та Mobile на землі. У CountEx числовий -1 та 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial перед викликом: явний нуль вибирає землю, а не відсутній контейнер.

## Повертає

Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та GetFoundItems.

## Поведінка

- Count з одним або двома аргументами шукає предмети, що належать self, включаючи екіпірування і вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але за винятком self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.
- У цьому Basic CountEx замінює загальний результат пошуку так само, як Count. Це відрізняється від довідки Stealth CountEx, де поля пошуку відновлюються. Збережіть UO.GetFoundItems() до підрахунку, якщо колишній масив ID ще потрібний.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Виконує пошук та підсумовує одиниці знайдених предметів. У цій стадії викликаються `FindType`, `FindFullQuantity`. Count з одним або двома аргументами шукає належні self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self. Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) - Тільки прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів. Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає. У цьому Basic CountEx замінює загальний результат пошуку так само, як Count. Це відрізняється від довідки Stealth CountEx, де поля пошуку відновлюються. Збережіть UO.GetFoundItems() до підрахунку, якщо колишній масив ID ще потрібний.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Метод `ResolveType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 3. ResolveType

Метод `ResolveType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `Types`.

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 4. ResolveType

Метод `ResolveType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `IsTargeting`, `GetWaitTargetQueue`, `CancelTarget`.

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 5. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `IgnoreTypeLists`, `SelectedIgnoreList`.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindType`.

#### 6. FindFullQuantity

Метод `FindFullQuantity` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindFullQuantity`.

#### 7. IsTargeting

Метод `IsTargeting` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsTargeting`.

#### 8. GetWaitTargetQueue

Метод `GetWaitTargetQueue` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWaitTargetQueue`.

#### 9. CancelTarget

Метод `CancelTarget` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CancelTarget`.

Підсумок зовнішньої команди: Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та GetFoundItems.


## Приклади

### Порахувати одиниці золота

```vb
# Порахувати одиниці золота
#
# Виконує пошук та підсумовує одиниці знайдених предметів.
#
# Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це
# число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та
# GetFoundItems.

SUB Main()
    # type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
    # Одна стопка з 1000 дасть units=1000, не 1.

    # type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Пояснення параметрів і виконання:**

- type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
- Одна стопка з 1000 дасть units=1000, не 1.

### Показати одиниці та кількість об'єктів окремо

```vb
# Показати одиниці та кількість об'єктів окремо
#
# Виконує пошук та підсумовує одиниці знайдених предметів.
#
# Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це
# число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та
# GetFoundItems.

SUB Main()
    # FindCount читається відразу після Count, до іншого пошуку.
    # Дві стоси по 50 дають 2 items та 100 units.

    # FindCount читається відразу після Count, до іншого пошуку.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Пояснення параметрів і виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items та 100 units.

### Продовжувати лише за достатньої кількості

```vb
# Продовжувати лише за достатньої кількості
#
# Виконує пошук та підсумовує одиниці знайдених предметів.
#
# Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це
# число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та
# GetFoundItems.

SUB Main()
    # 100 - поріг одиниць у цьому прикладі.
    # Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість
    # може змінитися.

    # 100 - поріг одиниць у цьому прикладі.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
