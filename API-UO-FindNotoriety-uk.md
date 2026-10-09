# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає іншого mobile по одному body/type та дозволеної notoriety. Підходить, коли потрібний певний вид персонажа з необхідним ставленням; розширені форми дозволяють обмежити радіус, висоту та hue. Це лише вибір об'єкта, не атака.

## Точний синтаксис

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Параметри

- `type` — Один числовий graphic тіла або hex-рядок; не serial, не type одягненої речі та не масив. 0x0190 (400) - чоловік-людина, 0x0191 (401) - жінка-людина; це різні точні фільтри. Для двох body потрібні окремі дзвінки або GetMobiles з маскою. -1 або 0xFFFF – будь-яке тіло.
- `notoriety` — Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел - будь-який із перерахованих. Це не колір одягу та не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 обирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера. Декілька значень об'єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна змішати плоский масив та окремі аргументи. Порядок значень пріоритет не задає. Нечислові токени виключаються; повністю хибна маска не знаходить нічого. Вкладені масиви є числами і ігноруються як помилкові елементи; багатовимірні маски не підтримуються. Особливість двоаргументної числової форми: тільки негативний код відключає фільтр, числовий 0xFFFF вважається буквальним кодом і зазвичай не знаходить нікого.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `nearest` — FALSE/0 за замовчуванням: перший, що відповідає порядку перерахування світу, без гарантії найближчого або меншого ID. TRUE/1: найближчий, при рівності менший serial.
- `maxZ` — Максимум abs(Z цілі - Z свого персонажа) включно, в одиницях Z світу. Це не число поверхів і клітини X/Y. maxZ=4 при Z гравця 10 допускає Z мети 6..14; 0 вимагає рівно однакову висоту. За умовчанням/при негативному числі береться UO.FindVertical(). На сходах рівна Z може виключити необхідну мету. Навіть мала різниця Z не доводить доступність поверху.
- `color` — Hue самого mobile: Integer або числова/hex-рядок. Негативне число (-1 за замовчуванням) та 0xFFFF – будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `container` — Відсутнє за замовчуванням: світ. При вказівці допустимі ground/"ground"/UO.Ground(), числа 0/1, а також -1/"my" як сумісні позначення світу саме в цій команді. Явний контейнер serial або "backpack" повертає 0: всередині контейнера немає mobiles. Чи не додає пошук речей.

## Повертає

Integer — serial обраного mobile або 0, якщо потрібного немає. Це ID, а не graphic/type, кількість знайдених об'єктів або TRUE/FALSE: використовуйте IF found <> 0 THEN, не found = TRUE. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

## Поведінка

- Пошук читає лише mobiles, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не запитує віддалені об'єкти у сервера.
- Відстань — геометрична max(abs(dx), abs(dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles із aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Від 2 до 7 аргументи. Для передачі maxZ потрібно вказати попередні distance та nearest. Для кількох notoriety у цій команді використовуйте одну маску "5|6" або плоский масив у другому аргументі; третій аргумент - distance, не другий статус.
- Важлива відмінність форм: два аргументи з ЧИСЛОВОЮ notoriety викликають bridge.FindNotoriety, скидають старі FindItem/FindCount/GetFoundItems і записують всі збіги. Два аргументи зі РЯДКОЮ/МАСИВОМ, а також будь-які форми з 3..7 аргументами повертають тільки ID, зберігаючи колишні поля Find*. Не читайте FindCount як результат розширеного запиту.
- Всі форми виключають self та Ignore, використовують межу Z; фільтри живий/бачимо та лінія огляду відсутні. Відсутність збігів повертає 0. Нечитаний type/distance/maxZ/color викликає помилку перетворення.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. RegisterCompactSearchApi

Реєструє точну кількість аргументів та імена параметрів.

Параметри не перетворюються на параметри іншої команди зі схожою назвою.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Готує маску та обмеження запиту.

Повертає перший відповідний serial або Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Перетворює скаляри та елементи плоскої маски у безліч цілих чисел.

Повністю хибна маска отримує маркер відсутності збігів; вкладений масив не перетворюється на 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Для двох аргументів із числовою notoriety скидає Find* та реєструє всі відповідні mobiles.

Повертає перший знайдений ID; враховує FindDistance та FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

Рядок/масив notoriety або розширена форма використовують FilterMobiles та необов'язкове сортування.

Повертає ID/0, не змінюючи загальні результати Find*.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Приклади показують готові процедури та повні функції користувача; внутрішні C#-методи окремо із BASIC не викликаються.


## Приклади

### Порахувати чоловіків та жінок з репутацією Enemy

```vb
SUB Main()
    # Числова notoriety=5: кожен виклик знову заповнює Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Зберігаємо першу кількість ДО другого пошуку.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0190 (400) - чоловіче людське тіло, 0x0191 (401) - жіноче. 5 - Enemy. Кожен виклик приймає ОДИН body; рядок 0x0190|0x0191 у цій позиції не підтримується. Використовуються поточні FindDistance/FindVertical.
- Після другого виклику FindItem/FindCount/GetFoundItems відносяться лише до жіночих тіл; перше кількість збережено в menCount. Повернутий man/woman — перший serial або 0, не кількість. NPC з такими тілами теж можуть потрапити до результату; привиди та інші раси до цих двох body не входять.

### Найближчий із двох статусів з обмеженням висоти

```vb
SUB Main()
    # Будь-який body; Enemy/Murderer; радіус 12; найближчий; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- -1 у першому параметрі - будь-яке тіло; -1 в шостому - будь-який hue. ground - світ. FindCount після цієї форми не оновлено; Використовуйте found.

### Масив статусів у другому параметрі

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Цей варіант повертає ID, але не замінює загальний набір Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Масив містить два коди. Відсутні хвостові аргументи означають поточний радіус/Z, nearest=FALSE та будь-який hue. Це не запис UO.FindNotoriety (type, 5, 6): там 6 було б радіусом.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
