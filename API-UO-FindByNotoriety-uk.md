# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить найближчого іншого персонажа/NPC з одним із зазначених статусів notoriety. Корисна, коли потрібно спочатку вибрати супротивника, союзника або мету, що спостерігається, а вже потім окремо вирішувати, атакувати її чи слідувати за нею.

## Точний синтаксис

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## Параметри

- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `notoriety` — Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел - будь-який із перерахованих. Це не колір одягу та не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 обирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежать від сервера. Кілька значень об'єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна змішати плоский масив та окремі аргументи. Порядок значень пріоритет не задає. Нечислові токени виключаються; повністю хибна маска не знаходить нічого. Вкладені масиви є числами і ігноруються як помилкові елементи; багатовимірні маски не підтримуються.
- `notoriety2` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety3` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety4` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety5` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety6` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety7` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety8` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety9` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety10` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety11` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety12` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety13` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety14` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety15` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety16` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety17` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety18` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety19` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety20` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety21` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety22` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety23` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety24` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety25` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety26` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety27` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety28` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety29` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety30` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.
- `notoriety31` — Додаткова необов'язкова маска notoriety; ті ж форми, що у notoriety. Поєднується з попередніми через OR, не визначає окремий радіус, hue, Z або пріоритет.

## Повертає

Integer — serial обраного mobile або 0, якщо потрібного немає. Це ID, а не graphic/type, кількість знайдених об'єктів або TRUE/FALSE: використовуйте IF found <> 0 THEN, не found = TRUE. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

## Поведінка

- Пошук читає лише mobiles, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не запитує віддалені об'єкти у сервера.
- Відстань — геометрична max(abs(dx), abs(dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles із aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Не змінює FindItem, FindCount або GetFoundItems. Ці поля можуть містити результати попередньої команди: використовуйте безпосередньо повернутий ID.
- Мінімум два аргументи: distance, notoriety. Максимум 32: радіус і до маски 31. Для більшої кількості значень передайте плоский масив одним аргументом. Видалення фільтра: -1/any/0xFFFF/порожній рядок або порожній масив окремо. Якщо поряд зазначені конкретні коди, вони зберігають обмеження.
- Виключає self. Дотримується UO.FindVertical() як межа різниці Z; параметра maxZ у цій команді немає. Завжди вибирає найближчого, за рівності - менший serial. Аргумент після notoriety - ще notoriety, не nearest і не body.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. RegisterCompactSearchApi

Реєструє точну кількість аргументів та імена параметрів.

Параметри не перетворюються на параметри іншої команди зі схожою назвою.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

Готує маску та обмеження запиту.

Повертає перший відповідний serial або Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

Перетворює скаляри та елементи плоскої маски у безліч цілих чисел.

Повністю хибна маска отримує маркер відсутності збігів; вкладений масив не перетворюється на 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Поєднує окремі аргументи та елементи переданих плоских масивів.

Перший distance не входить у маску.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

Виключає self/Ignore, перевіряє відстань, Z та дозволені notoriety.

Результат сортується на відстані, потім serial; FindItem не оновлюється.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Приклади показують готові процедури та повні функції користувача; внутрішні C#-методи окремо із BASIC не викликаються.


## Приклади

### Вибрати найближчу мету та зберегти її ім'я

```vb
SUB Main()
    # 12 - радіус, 5 | 6 - Enemy або Murderer, а не body.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Збережений opponent можна використовувати пізніше; цей приклад не атакує. Також діє поточний FindVertical, навіть якщо мета близька до X/Y.

### Список статусів із масиву плюс окремий код

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # Це вже окрема ігрова дія, а не частина пошуку.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- allowed містить Enemy, окремий 6 додає Murderer. Статуси поєднуються, а не сортуються за пріоритетом. Приклад вимагає атаки одного знайденого живого mobile; правила сервера визначають допустимість.

### Повна функція пошуку на однаковій висоті

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # Зберігаємо налаштування цього runtime та відновлюємо його після пошуку.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**Пояснення параметрів і виконання:**

- radius – радіус X/Y у клітинах. FindVertical(0) вимагає однакову Z; це не перевірка поверху чи стін. Функція повертає ID/0, а Finally зберігає налаштування інших частин скрипту.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
