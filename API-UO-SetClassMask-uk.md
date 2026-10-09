# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Створює або замінює власний клас екіпірування для classMask у UO.AttackNearest. Ви вибираєте ім'я та graphic/type речей; вбудовані назви професій не потрібні.

## Точний синтаксис

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Параметри

- `name` — Непустий рядок з вашою назвою, наприклад "DTMH", "моя_група", "арчер_з_щитом". Регістр не важливий, прогалини по краях забираються. | , ; заборонено: це роздільники пріоритетів. any/all/-1 зарезервовані для відключення фільтра.
- `required` — Один type, плоский масив альтернатив або масив обов'язкових груп. Кожна група - type або плоский масив. Потрібна хоча б одна річ із кожної групи; порожні обов'язкові групи неприпустимі. Кожен type - Integer/числова/hex-рядок 1..65534. Вкладеність глибше за масив груп не приймається. Це graphic речей, які не serial і не body персонажа.
- `forbidden` — Необов'язковий type або плаский масив заборонених типів. За замовчуванням заборонених речей немає; порожній масив також дозволено. Якщо будь-яка така річ одягнена, правило не збігається. Ті самі межі 1..65534; -1/any тут не приймаються. Цілком забороняти всі альтернативи обов'язкової групи не можна.

## Повертає

Integer 1 — правило перевірено та записано. Помилковий тип/ім'я/порожня обов'язкова група/суперечність викликає помилку скрипта, яку можна перехопити TRY/CATCH; колишнє правило зберігається. Чи не повертає serial або знайдених персонажів, не починає атаку.

## Поведінка

- Ім'я — мітка користувача, а не серверна професія. Можна назвати правило DTMH, мою групу або будь-яким іншим словом. Двигун не визначає навички/клас на сервері на ім'я персонажа.
- У required один type або плоский масив означає хоча б одну річ зі списку. Масив груп означає: потрібна хоча б одна річ із КОЖНОЇ групи. Наприклад [шкіра, палиці] вимагає шкіру І палицю. Це набір альтернатив, а не вимога одягнути весь перерахований гардероб.
- Будь-яка одягнена річ із forbidden виключає персонажа з цього правила, навіть при виконаних required. Шкіра плюс заборонений chain не проходить правило шкіри. Інші правила продовжують перевірятись.
- Враховуються лише завантажені речі, надіті на шарах 1..24 крім рюкзака 21. Вміст рюкзака/скриньки, маунт 25, магазин 26..28 та банк 29 не вважаються одягом. Порівнюється graphic/type; serial, ім'я та hue речі тут не використовуються.
- Список без завантаженого відповідного екіпірування не збігається. Відсутність забороненої речі в локальних даних не доводить її відсутність на сервері, якщо сервер ще не надіслав екіпірування. Клієнт не вгадує приховані дані.
- Правила належать одному runtime скрипту, включаючи його функції та Include; не передаються іншим самостійним запускам та не зберігаються у профіль. При новому запуску визначте їх знову, наприклад, загальною процедурою налаштування. Повторний SetClassMask замінює правило з тим самим ім'ям тільки після повної перевірки нових даних.
- Масиви копіюються під час реєстрації. Зміна вихідного масиву не змінює правило: повторіть SetClassMask. Кілька правил, що збіглися, дозволяються порядком імен в classMask. Жодних стандартних таблиць одягу сервера немає.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ReadClassName

Перевіряє ім'я та зарезервовані роздільники.

Жодного словника фіксованих професій.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Перевіряє типи та створює окремі множини graphic.

Скриптові масиви після виклику не змінюють правило.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Перевіряє суперечності та атомарно замінює правило під блокуванням словника.

Повертає 1; при помилці заміни немає.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

Правила зберігаються в екземплярі InjectionApiUO, без мережних пакетів та без запису настройок профілю.


## Приклади

### DTMH: своя шкіра без chain

```vb
FUNCTION Gear(ParamArray values())
    # Повертає масив переданих значень, без пошуку гри.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Будь-яка одна перерахована шкіряна річ; жодного chain із заборони.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- DTMH – тільки ваше ім'я. Значення myLeather/forbiddenChain — приклади: замініть/доповніть реальними graphic вашого сервера. Плоский список означає OR, а не повний комплект.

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

### Повний набір обов'язкових типів через DIM

```vb
SUB Main()
    # Дві окремі групи: потрібно надіти ОБИД зазначеного типу.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # Речі у рюкзаку не підходять. Hue речей не враховується.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- DIM required[1] створює два елементи з індексами 0 та 1. Дві вкладені групи вимагають torso та weapon; плоский [torsoType,weaponType] означав би torso АБО weapon.

### Змінити одяг у правилі перед наступною атакою

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Хочемо тепер шукати інший graphic: однієї зміни масиву мало.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Повторна реєстрація замінює копію правила. Старе ім'я залишається тим самим, тому рядок пріоритетів переписувати не потрібно.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
