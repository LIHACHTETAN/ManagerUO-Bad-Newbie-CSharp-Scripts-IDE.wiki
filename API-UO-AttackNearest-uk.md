# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вибирає одну потрібну бойову мету і передає її обробникові атаки. Фільтри обмежують допустимі персонажі; Користувальницький classMask задає екіпірування і пріоритет класів, nearest - вибір усередині класу.

## Точний синтаксис

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Параметри

- `notoriety` — Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел - будь-який із перерахованих. Це не колір одягу та не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 обирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `body` — Graphic тіла персонажа/NPC, не ID конкретного персонажа та не type одягненої броні. Число, hex-рядок, рядок "0x0190|0x0191" або масив чисел. 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Маска поєднує обидва тіла. Список автоматично не включає інші раси, привидів або перетворення; [Таблиця стандартних тіл](API-human). Негативне число (-1 за замовчуванням), 0xFFFF, "any", порожній рядок або порожній масив окремо - будь-яке тіло. Невідомий текст без допустимого числа дає результат.
- `maxZ` — Максимум abs(Z цілі - Z свого персонажа) включно, в одиницях Z світу. Це не число поверхів і клітини X/Y. maxZ=4 при Z гравця 10 допускає Z мети 6..14; 0 вимагає рівно однакову висоту. За умовчанням/при негативному числі береться UO.FindVertical(). На сходах рівна Z може виключити необхідну мету. Навіть мала різниця Z не доводить доступність поверху.
- `nearest` — true/1 за замовчуванням вибирає найближчого відповідного персонажа; рівну відстань дозволяється меншим serial. false/0 зберігає перший відповідний об'єкт у порядку списку клієнта, не вибирає найдальшого. При classMask спочатку діє пріоритет класу, потім відстань усередині класу.
- `color` — Hue самого mobile: Integer або числова/hex-рядок. Негативне число (-1 за замовчуванням) та 0xFFFF – будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `classMask` — Імена правил, заздалегідь визначених UO.SetClassMask у цьому ж скриптовому runtime. Наприклад "DTMH|мисливець|запасний" - пріоритет зліва направо; також допускається масив рядків. Назви будь-які, регістр не важливий. Розділювачі рядка: |, кома або ;. Будь-яке невідоме ім'я/порожній елемент у списку скасовує вибір повністю: результат 0, атаки немає. Це не числова бітова маска: 7 не означає три класи. Пропущений аргумент -1, "-1", "any", "all" або порожній рядок окремо відключають фільтр класів. Mage/Tank/Archer не вбудовані: без реєстрації таких правил збігів не буде.
- `aliveOnly` — true/1 виключає mobiles з IsDead != 0; false/0 за умовчанням не додає цієї умови. Не порівняння HP з нулем, не пошук трупів-предметів і не гарантія, що ціль залишиться живою після виклику.
- `visibleOnly` — true/1 вимагає IsVisible=1 за поточним станом ClassicUO; false/0 за умовчанням не додає умову. Це видимість завантаженого об'єкта клієнту, а чи не перевірка стін/лінії огляду. Для геометричної перевірки є окрема UO.CheckLOS із координатами; сервер все одно може відхилити дію.

## Повертає

Integer — serial вибраного mobile, або 0, коли потрібної мети немає або classMask недійсний. Це не 1/0-прапор, не body/type, не відстань та не підтвердження удару. Перевіряйте enemy <> 0; enemy = true порівнює ID з 1 і тут неправильно. При ненульовому ID обробник ClassicUO ще може показати підтвердження атаки Innocent; сервер може відхилити дію.

## Поведінка

- Пошук локальний: тільки завантажені mobiles. Враховується Ignore; self виключений, крім явного includeSelf=true у командах, що його підтримують. Контейнери та предмети не є mobiles.
- Умови застосовуються разом (AND). Допустимі альтернативи всередині body/notoriety об'єднані через OR. Пошук не змінює FindItem, FindCount та GetFoundItems.
- У body/notoriety маска з допустимими числами використовує саме їх: "any|5" все одно обмежує значенням 5. Порожні/невірні елементи поруч із допустимими числами ігноруються. Для відсутності обмеження передайте -1 окремо. Не переносіть це правило на classMask: невідома назва класу відхиляє весь список.
- Команди не відкривають область світу, не біжать до мети та не перевіряють прохідність маршруту. Між вибором та обробкою сервером стан світу може змінитися.
- Передача true та 1 рівнозначна для прапорів, false та 0 також. Інші ненульові числа теж перетворюються на true, але 8/9 не є окремими режимами; Використовуйте зрозумілі true/false.
- Ім'я — мітка користувача, а не серверна професія. Можна назвати правило DTMH, мою групу або будь-яким іншим словом. Двигун не визначає навички/клас на сервері на ім'я персонажа.
- У required один type або плоский масив означає хоча б одну річ зі списку. Масив груп означає: потрібна хоча б одна річ із КОЖНОЇ групи. Наприклад [шкіра, палиці] вимагає шкіру І палицю. Це набір альтернатив, а не вимога одягнути весь перерахований гардероб.
- Будь-яка одягнена річ із forbidden виключає персонажа з цього правила, навіть при виконаних required. Шкіра плюс заборонений chain не проходить правило шкіри. Інші правила продовжують перевірятись.
- Враховуються лише завантажені речі, надіті на шарах 1..24 крім рюкзака 21. Вміст рюкзака/скриньки, маунт 25, магазин 26..28 та банк 29 не вважаються одягом. Порівнюється graphic/type; serial, ім'я та hue речі тут не використовуються.
- Список без завантаженого відповідного екіпірування не збігається. Відсутність забороненої речі в локальних даних не доводить її відсутність на сервері, якщо сервер ще не надіслав екіпірування. Клієнт не вгадує приховані дані.
- Правила належать одному runtime скрипту, включаючи його функції та Include; не передаються іншим самостійним запускам та не зберігаються у профіль. При новому запуску визначте їх знову, наприклад, загальною процедурою налаштування. Повторний SetClassMask замінює правило з тим самим ім'ям тільки після повної перевірки нових даних.
- Масиви копіюються під час реєстрації. Зміна вихідного масиву не змінює правило: повторіть SetClassMask. Кілька правил, що збіглися, дозволяються порядком імен в classMask. Жодних стандартних таблиць одягу сервера немає.
- Підтримуються 1.9 позиційних аргументів. Пропускати можна хвіст; щоб встановити classMask, потрібно передати перші шість аргументів. Використовуйте іменовані VAR, щоб бачити значення кожної позиції.
- Вибирається одна ціль, атака відправляється один раз. Це не автоматичний цикл бою. Без classMask фільтр екіпірування та читання речей не виконуються.
- Спочатку загальні фільтри, потім пріоритет ліворуч, потім nearest. nearest=false все одно зберігає пріоритет класів, але всередині першого відповідного класу вибирає перший mobile у списку клієнта.
- Стара спроба пошуку підрядка в імені/титулі замінена правилами екіпірування. Перенести такі скрипти на явний SetClassMask; Ім'я персонажа більше не видає його за певний клас.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. CompactAttackNearest

Розбирає дев'ять позиційних значень та значення за замовчуванням.

Чи не створює власний бойовий цикл.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Один раз дозволяє всі імена у знімок правил. Невідоме ім'я відхиляє список.

Жодної заміни порожнім фільтром або пошуком на ім'я mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Виключає self/Ignore; перевіряє distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

Фільтри використовуються до пріоритету класу.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

На ігровому потоці за одне звернення знімає graphic одягнених речей.

Перебирає екіпірування одного mobile, не всі предмети світу; нічого не запитує у сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

Один прохід по кандидатам: менший номер класу, потім дистанція та serial.

Повне сортування списку не потрібне. При nearest=false зберігається перший усередині класу.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Викликає GameActions.Attack, включаючи штатне підтвердження потенційно кримінальної атаки.

Повернутий ID означає вибір мети, не вдалий удар.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Вартість залежить від кількості завантажених кандидатів, їх речей та правил. Немає нових потоків, очікування чи мережевого опитування екіпірування.


## Приклади

### Найближчий Enemy у п'яти клітинах: коротка форма

```vb
SUB Main()
    # 5 = Enemy по notoriety; Другий 5 = радіус, це різні параметри.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # І тут атаки був.
        RETURN
    END IF
    # Запам'ятовуємо ID вже обраної мети наступних дій скрипта.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Пояснення параметрів і виконання:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask вимкнено, aliveOnly=false, visibleOnly=false. Для обов'язкового виключення мертвих використовуйте повну форму нижче.

### Тільки задані тіла та та ж висота: усі прапори без класів

```vb
SUB Main()
    # Кожна змінна відповідає одній позиції дзвінка нижче.
    VAR status = "5|6"          # Enemy або Murderer, не 5-й/6-й предмет.
    VAR radius = 8              # Радіус клітин 8, не затримка.
    VAR bodies = "0x0190|0x0191" # Тільки ці два body; не тип броні.
    VAR heightTolerance = 0     # Z мети повинен збігтися з Z гравця.
    VAR chooseNearest = true    # Найближчий із відфільтрованих.
    VAR bodyHue = -1            # Hue тіла не обмежуємо; 0 означав би hue 0.
    VAR equipmentClasses = -1   # Немає фільтру одягу/пріоритету класів.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- maxZ=0 корисний для суворого порівняння висоти, але може відсікнути мету на сходинці. visibleOnly не перевіряє стіну. Усі дев'ять аргументів підписано; повертається ID, не true.

### Свої назви, свої речі та порядок атаки

```vb
FUNCTION Gear(ParamArray values())
    # Повертає масив переданих значень, без пошуку гри.
    RETURN values
END FUNCTION

SUB Main()
    # Зразкові graphic/type. Звірте свої речі через Info/GetType.
    # У списку тільки дозволені типи, це не serial предметів.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: одна річ із leather І одна з staves; chain заборонено.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # мисливець: одна річ із bows; решту речей не обмежуємо.
    UO.SetClassMask("охотник", bows)
    # тяжкий: хоча б одна перерахована пластинчаста річ.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy АБО Murderer.
    VAR distance = 12         # До клітин 12 X/Y включно.
    VAR body = -1             # Будь-яке тіло не тільки human.
    VAR maxZ = 8              # Різниця висот не більша за 8 одиниць Z.
    VAR nearest = true        # Найближчий ВСЕРЕДИНІ першого доступного класу.
    VAR color = -1            # Будь-який hue тіла, одяг по hue не фільтруємо.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # Відсіваємо мертвих mobiles.
    VAR visibleOnly = true    # Видимих клієнту; це не CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest вже направила мету в обробник атаки; другий Attack не потрібний.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку вибирається DTMH; тільки якщо відповідних DTMH немає - важкий, потім мисливець. DTMH на клітинах 10 має пріоритет над важким на клітинах 2. Для зворотного порядку змініть рядок classMask. З двох DTMH вибирається найближчий.
- Gear — повністю наведена функція користувача BASIC, не окрема команда UO. Два масиви Gear(leather, staves) утворюють дві обов'язкові групи. Додавання типу leather розширює альтернативи; не вимагає вдягати дві шкіряні речі.

### nearest=false: перший у списку, а не найдальший

```vb
SUB Main()
    # Не потрібен порядок на відстані; вимагаємо Enemy, живий та видимий.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Пояснення параметрів і виконання:**

- 10 - радіус, 4 - допустима різниця Z, обидва -1 після прапора відключають color і classMask. Порядок списку клієнтів не гарантовано між оновленнями світу. Для очікуваної близькості використовуйте true.

### Перевпорядкувати власні групи

```vb
FUNCTION Gear(ParamArray values())
    # Повертає масив переданих значень, без пошуку гри.
    RETURN values
END FUNCTION

SUB Main()
    # Зразкові graphic/type. Звірте свої речі через Info/GetType.
    # У списку тільки дозволені типи, це не serial предметів.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: одна річ із leather І одна з staves; chain заборонено.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # мисливець: одна річ із bows; решту речей не обмежуємо.
    UO.SetClassMask("охотник", bows)
    # тяжкий: хоча б одна перерахована пластинчаста річ.
    UO.SetClassMask("тяжёлый", plate)

    # Той самий одяг, але тепер мисливець важливіший за DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Змінюється лише порядок позначок: жодних нових таблиць одягу чи назв у клієнті додавати не потрібно. Щоб заборонити важкий fallback, видаліть його з priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
