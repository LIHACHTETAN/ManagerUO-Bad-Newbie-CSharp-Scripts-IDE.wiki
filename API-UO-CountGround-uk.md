# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Виконує пошук та підсумовує одиниці знайдених предметів.

## Точний синтаксис

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` — Hue предмет; -1 або 0xFFFF – будь-який колір. У Count(type) та CountGround(type) за замовчуванням -1.
- `Color` — Hue предмет; -1 або 0xFFFF – будь-який колір. У Count(type) та CountGround(type) за замовчуванням -1.

## Повертає

Integer - сума max(1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються FindItem, FindCount, FindFullQuantity та GetFoundItems.

## Поведінка

- Count з одним або двома аргументами шукає предмети, що належать self, включаючи екіпірування і вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але за винятком self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.
- У цьому Basic CountEx замінює загальний результат пошуку так само, як Count. Це відрізняється від довідки Stealth CountEx, де поля пошуку відновлюються. Збережіть UO.GetFoundItems() до підрахунку, якщо колишній масив ID ще потрібний.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. CountGround

Виконує пошук та підсумовує одиниці знайдених предметів. Count з одним або двома аргументами шукає належні self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self. Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) - Тільки прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів. Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає. У цьому Basic CountEx замінює загальний результат пошуку так само, як Count. Це відрізняється від довідки Stealth CountEx, де поля пошуку відновлюються. Збережіть UO.GetFoundItems() до підрахунку, якщо колишній масив ID ще потрібний.

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CountGround`.

#### 2. CountGround

Метод `CountGround` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Count`.

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CountGround`.

#### 3. Count

Метод `Count` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `FindDistance`.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Count`.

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
    # type=0x0EED, color=-1. Область - земля поруч із персонажем.
    # Одна стопка з 1000 дасть units=1000, не 1.

    # type=0x0EED, color=-1. Область - земля поруч із персонажем.
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**Пояснення параметрів і виконання:**

- type=0x0EED, color=-1. Область - земля поруч із персонажем.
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
    VAR units = UO.CountGround(0x0EED, -1)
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
    VAR units = UO.CountGround(0x0EED, -1)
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

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
