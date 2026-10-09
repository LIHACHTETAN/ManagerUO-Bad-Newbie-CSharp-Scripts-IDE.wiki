# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Отримує масив ID відповідних завантажених персонажів/NPC. Потрібний, коли скрипту треба перевірити кілька цілей, вибрати свою, порахувати оточення чи додати власну умову перед дією.

## Точний синтаксис

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Параметри

- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `notoriety` — Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел - будь-який із перерахованих. Це не колір одягу та не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 обирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера.
- `body` — Graphic тіла персонажа/NPC, не ID конкретного персонажа та не type одягненої броні. Число, hex-рядок, рядок "0x0190|0x0191" або масив чисел. 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Маска поєднує обидва тіла. Список автоматично не включає інші раси, привидів або перетворення; [Таблиця стандартних тіл](API-human). Негативне число (-1 за замовчуванням), 0xFFFF, "any", порожній рядок або порожній масив окремо - будь-яке тіло. Невідомий текст без допустимого числа дає результат.
- `maxZ` — Максимум abs(Z цілі - Z свого персонажа) включно, в одиницях Z світу. Це не число поверхів і клітини X/Y. maxZ=4 при Z гравця 10 допускає Z мети 6..14; 0 вимагає рівно однакову висоту. За умовчанням/при негативному числі береться UO.FindVertical(). На сходах рівна Z може виключити необхідну мету. Навіть мала різниця Z не доводить доступність поверху.
- `nearest` — true/1 сортує масив від ближнього до далекого, потім serial при рівності. За замовчуванням false/0 зберігає порядок клієнта. Це не додатковий радіус і вибір одного об'єкта.
- `includeSelf` — true/1 дозволяє увімкнути self, якщо всі інші фільтри та Ignore це допускають. false/0 за замовчуванням виключає self. Увімкнення не гарантує наявність self в результаті.
- `aliveOnly` — true/1 виключає mobiles з IsDead != 0; false/0 за умовчанням не додає цієї умови. Не порівняння HP з нулем, не пошук трупів-предметів і не гарантія, що ціль залишиться живою після виклику.
- `visibleOnly` — true/1 вимагає IsVisible=1 за поточним станом ClassicUO; false/0 за умовчанням не додає умову. Це видимість завантаженого об'єкта клієнту, а чи не перевірка стін/лінії огляду. Для геометричної перевірки є окрема UO.CheckLOS із координатами; сервер все одно може відхилити дію.

## Повертає

Array<Integer> — serial mobiles. Порожній масив означає відсутність збігів; перевіряйте GetArrayLength перед targets[0]. Немає body/type, не сумарні HP, не 1/0. Форма без аргументів все одно застосовує FindDistance/FindVertical/Ignore та виключає self.

## Поведінка

- Пошук локальний: тільки завантажені mobiles. Враховується Ignore; self виключений, крім явного includeSelf=true у командах, що його підтримують. Контейнери та предмети не є mobiles.
- Умови застосовуються разом (AND). Допустимі альтернативи всередині body/notoriety об'єднані через OR. Пошук не змінює FindItem, FindCount та GetFoundItems.
- У body/notoriety маска з допустимими числами використовує саме їх: "any|5" все одно обмежує значенням 5. Порожні/невірні елементи поруч із допустимими числами ігноруються. Для відсутності обмеження передайте -1 окремо. Не переносіть це правило на classMask: невідома назва класу відхиляє весь список.
- Команди не відкривають область світу, не біжать до мети та не перевіряють прохідність маршруту. Між вибором та обробкою сервером стан світу може змінитися.
- Передача true та 1 рівнозначна для прапорів, false та 0 також. Інші ненульові числа теж перетворюються на true, але 8/9 не є окремими режимами; Використовуйте зрозумілі true/false.
- Підтримуються 0.8 позиційних аргументів. classMask та color у цій команді відсутні; не переносіть сюди порядок аргументів AttackNearest.
- Масив – знімок ID. Ціль може зникнути пізніше; повторно перевірте Exists, якщо між пошуком та дією було очікування. Нічого не атакує самотужки.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. CompactGetMobiles

Розбирає 0..8 аргументів; nearest за замовчуванням false.

Передає фільтри без параметрів classMask та color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Перебирає завантажені mobiles та застосовує умови.

Чи не будує маршрут і не відправляє атаку.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

При nearest=true сортує по дистанції та serial, потім створює масив значень Integer.

Порожній пошук повертає масив довжини 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

Це локальний список об'єктів, що не серверний запит повного населення карти.


## Приклади

### Вибрати найближчого союзника та включити слідування

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; призначається сервером.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # Дистанція Follow=2 — окреме налаштування від radius=12 пошуку.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Пояснення параметрів і виконання:**

- nearestFirst=true робить allies[0] найближчим союзником. Follow включає фонову ходьбу; зупиняється UO.Follow(0). Назва/клас союзника не визначаються цією командою.

### Порахувати небезпечні цілі та вибрати дію за їх числом

```vb
SUB Main()
    # Статуси 5/6, радіус 5, будь-яке тіло, перепад Z до 4, без сортування/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # За кількох цілей цей сценарій атаки не починає.
        UO.Alarm()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Тут nearest=false доречний: важливий лічильник. GetArrayLength – число mobiles, не кількість предметів у стосі. Alarm друкує повідомлення у журнал.

### Список на тій же клітині та висоті з включенням себе

```vb
SUB Main()
    # Обмежуємо і X/Y, і Z, після чого вважаємо інших персонажів.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- distance=0 – однакові X/Y, maxZ=0 – однаковий Z. body обмежений двома graphic. includeSelf=true дозволяє self, але він, як і раніше, повинен підходити по body і aliveOnly. Приклад повідомляє про інших персонажів на тій самій клітині.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
