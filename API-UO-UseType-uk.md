# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить один предмет потрібного graphic/type та застосовує його. Наприклад, випити зілля з рюкзака, відкрити поряд рюкзак або використовувати річ з вибраного контейнера. Персонажу ця команда не шукає та не переміщає. Якщо предмет потребує прицілу, ціль потрібно підготувати окремо.

## Точний синтаксис

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Параметри

- `type` — Graphic предмета: число або hex-рядок; наприклад 0x0F0C – тип лікувального зілля, 0x0E75 – рюкзака. Це не serial і не персонаж body. Негативне число або 0xFFFF дозволяють будь-який type; для осмисленої дії краще точний graphic.
- `ObjType` — Graphic предмета: число або hex-рядок; наприклад 0x0F0C – тип лікувального зілля, 0x0E75 – рюкзака. Це не serial і не персонаж body. Негативне число або 0xFFFF дозволяють будь-який type; для осмисленої дії краще точний graphic.
- `color` — Hue предмета, за замовчуванням -1 (будь-який). Будь-яке негативне число чи 0xFFFF знімає фільтр; 0 вибирає саме незабарвлену річ. Чи не notoriety і не колір тексту.
- `Color` — Hue предмета, за замовчуванням -1 (будь-який). Будь-яке негативне число чи 0xFFFF знімає фільтр; 0 вибирає саме незабарвлену річ. Чи не notoriety і не колір тексту.
- `container` — Типово -1: свій рюкзак та завантажені вкладені контейнери. "my" означає те саме. "backpack" або очевидний serial контейнера задають корінь рекурсивного обходу. ground/"ground"/UO.Ground(), числові 0/1 позначають лише предмети світу. Self не є синонімом backpack; Використовуйте явний рюкзак. Невідомий/нульовий об'єктний аліас може дозволитися як рюкзак: контейнер, що передається, попередньо перевіряйте через Exists.
- `distance` — Максимальна геометрична дальність X/Y, не довжина колії. За умовчанням або за негативного аргументу - FindDistance. 0 означає ту ж клітину. У речей у контейнері клієнт враховує відстань до власника.
- `nearest` — За замовчуванням TRUE: вибрати найближчу річ, якщо менше serial. FALSE: перший знайдений при обході без сортування. Чи не кількість предметів і не режим бігу.
- `maxZ` — Максимальна абсолютна різниця світової висоти Z із персонажем. За замовчуванням або за негативного аргументу - FindVertical. 0 вимагає однакового Z. Для речі у сумці використовується висота зовнішнього контейнера землі або персонажа-власника; внутрішні координати гампа не вважають світовими. Це фільтр висоти, не перевірка прохідності чи лінії огляду.

## Повертає

Integer - serial предмета, для якого викликаний UseObject; 0, якщо збігів немає. Навіть реєстрація із ReturnKind Any фактично повертає число. Це не TRUE/FALSE та не підтвердження застосування сервером: перевіряйте used <> 0, а не used = TRUE. Для успіху ефекту потрібна окрема перевірка стану, вмісту чи журналу.

## Поведінка

- Від 1 до 6 аргументи. Щоб встановити дальність, вкажіть також color і container. Щоб встановити maxZ, заповніть усі шість позицій. Масив type, маска через | та додаткових цілей цією командою не приймаються.
- Звичайні форми з Integer/String та розширені форми використовують CompactUseType: тільки items, Ignore, відстань та висота; контейнери обходяться рекурсивно вже завантаженим вмістом. Контейнер для завантаження автоматично не відкривається. FindItem/FindCount/GetFoundItems цією гілкою не оновлюються.
- Висота спільних власників та контейнерів обчислюється один раз за виклик, щоб не повторювати обхід для кожної стопки. Циклічний або надмірно глибокий ланцюжок контейнерів (128 ланок без знайденого кореня) не використовується як збіг за висотою.
- Збережено загальну сумісну реєстрацію двох Any: вона спрямовує виклик у bridge.UseType, який використовує FindType по рюкзаку, оновлює Find* та вибирає перший результат. Для передбачуваної компактної форми використовуйте Integer/String, а не неявні перетворення невідповідних видів значень.
- UseObject відправляє дію застосування, але команда не чекає на target, лікування, випивання, відкриття вікна або серверної відмови. Дальність пошуку не розширює допустиму сервером дальність використання.
- За відсутності збігу компактна форма друкує повідомлення та повертає 0. За відсутності персонажа/зв'язку результат слід вважати дозволом на дію. Для точного використання ID використовуйте [UO.UseObject](API-UO-UseObject-uk).

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. CompactUseType

Перетворює параметри, отримує предмети та застосовує фільтри type/hue/Ignore/distance/Z.

Вибирає один serial, викликає UseObject; Find* не заповнює.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Бере GetWorldItems для ground або обходить GetContent кореня та вкладених предметів із захистом від повторного відвідування.

Тільки дані клієнта; відсутні contents не запитує.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

Піднімається ContainerOf до зовнішнього контейнера або mobile і читає його світову Z.

Загальний корінь кешується однією виклик; цикли та занадто глибокий ланцюг не допускаються.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

Загальна сумісна форма Any/Any застосовує перший результат FindType із backpack.

Повертає serial/0 та оновлює Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

Приклади використовують точні числові аргументи компактної форми. Вибір речі та підтвердження ігрового ефекту – різні етапи.


## Приклади

### Застосувати лікувальне зілля з рюкзака

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # Єдиний параметр - type; колір будь-який, корінь рюкзак.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used - ID застосованої речі, не величина відновленого здоров'я.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0F0C – приклад стандартного типу лікувального зілля. Сервер може відхилити дію через стан персонажа, затримки чи власних правил. Колір та дальність окремо не задані: діють defaults.

### Відкрити найближчий рюкзак на землі в межах двох клітин

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0E75 - type рюкзака, -1 - будь-який hue, ground - предмети світу. 2 – клітини X/Y, TRUE – найближчий, 4 – різниця Z. Повернення bag - ID. Доступ до вмісту визначає сервер; команда не вибирає рюкзак.

### Використовувати предмет із заздалегідь вибраного контейнера

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # Контейнер повинен бути відкритий заздалегідь, щоб вміст був завантажений.
    # 0 – точний hue, 2 – радіус, FALSE – без сортування, 16 – допуск Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Перед запуском виберіть потрібний контейнер та відкрийте його у грі.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- itemType - graphic речі, source - окремий контейнер serial. Помічник повертає serial/0 так само, як і UseType. Навіть знайдену річ сервер може забороняти використовувати із чужого чи віддаленого контейнера.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
