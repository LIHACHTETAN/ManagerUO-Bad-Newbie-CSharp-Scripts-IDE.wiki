# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Виконує пошук та підсумовує одиниці знайдених предметів.

## Точний синтаксис

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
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

#### 1. Count

Виконує пошук та підсумовує одиниці знайдених предметів. Count з одним або двома аргументами шукає належні self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self. Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) - Тільки прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів. Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає. У цьому Basic CountEx замінює загальний результат пошуку так само, як Count. Це відрізняється від довідки Stealth CountEx, де поля пошуку відновлюються. Збережіть UO.GetFoundItems() до підрахунку, якщо колишній масив ID ще потрібний.

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Count`.

#### 2. Count

Метод `Count` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Count`.

#### 3. Count

Метод `Count` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Count`.

#### 4. Count

Метод `Count` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Count`.

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Count`.

#### 5. Count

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
    # type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
    # Одна стопка з 1000 дасть units=1000, не 1.

    # type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
