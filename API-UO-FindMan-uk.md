# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить один serial по notoriety, відстані, висоті, тілу та hue. Застосовується попереднього вибору мети без автоматичної атаки.

## Точний синтаксис

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Параметри

- `notoriety` — Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел - будь-який із перерахованих. Це не колір одягу та не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 обирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань - max (abs (dx), abs (dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `nearest` — За замовчуванням true/1 — найближчий, при рівній дистанції менший serial; false/0 - перший у списку клієнта, не найдальший.
- `maxZ` — Максимум abs(Z цілі - Z свого персонажа) включно, в одиницях Z світу. Це не число поверхів і клітини X/Y. maxZ=4 при Z гравця 10 допускає Z мети 6..14; 0 вимагає рівно однакову висоту. За умовчанням/при негативному числі береться UO.FindVertical(). На сходах рівна Z може виключити необхідну мету. Навіть мала різниця Z не доводить доступність поверху.
- `body` — Graphic тіла персонажа/NPC, не ID конкретного персонажа та не type одягненої броні. Число, hex-рядок, рядок "0x0190|0x0191" або масив чисел. 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Маска поєднує обидва тіла. Список автоматично не включає інші раси, привидів або перетворення; [Таблиця стандартних тіл](API-human). Негативне число (-1 за замовчуванням), 0xFFFF, "any", порожній рядок або порожній масив окремо - будь-яке тіло. Невідомий текст без допустимого числа дає результат.
- `color` — Hue самого mobile: Integer або числова/hex-рядок. Негативне число (-1 за замовчуванням) та 0xFFFF – будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `includeSelf` — true/1 дозволяє self при дотриманні інших фільтрів; false/0 за замовчуванням виключає. Ignore діє і для self.

## Повертає

Integer serial або 0 без результату. Перевіряйте id <> 0; це не Boolean і не кількість. Не змінює FindItem/FindCount/GetFoundItems і не починає атаку.

## Поведінка

- Пошук локальний: тільки завантажені mobiles. Враховується Ignore; self виключений, крім явного includeSelf=true у командах, що його підтримують. Контейнери та предмети не є mobiles.
- Умови застосовуються разом (AND). Допустимі альтернативи всередині body/notoriety об'єднані через OR. Пошук не змінює FindItem, FindCount та GetFoundItems.
- У body/notoriety маска з допустимими числами використовує саме їх: "any|5" все одно обмежує значенням 5. Порожні/невірні елементи поруч із допустимими числами ігноруються. Для відсутності обмеження передайте -1 окремо. Не переносіть це правило на classMask: невідома назва класу відхиляє весь список.
- Команди не відкривають область світу, не біжать до мети та не перевіряють прохідність маршруту. Між вибором та обробкою сервером стан світу може змінитися.
- Передача true та 1 рівнозначна для прапорів, false та 0 також. Інші ненульові числа теж перетворюються на true, але 8/9 не є окремими режимами; Використовуйте зрозумілі true/false.
- Точний порядок: notoriety, distance, nearest, maxZ, body, color, includeSelf. Відрізняється від AttackNearest та GetMobiles.
- Немає параметрів classMask, aliveOnly або visibleOnly. За потреби перевіряйте знайдений ID окремо; для вибору серед усіх живих/видимих ​​використовуйте GetMobiles, щоб мертвий найближчий не заступав інших.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. CompactFindMan

Розбирає 1..7 аргументів.

Застосовує спільні фільтри через FilterMobiles.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Повертає відповідні mobiles.

При nearest=true потім сортування на відстані і serial; FirstOrDefault повертає ID/0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Пошук не має побічного ефекту атаки.


## Приклади

### Знайти та зберегти найближчого союзника

```vb
SUB Main()
    # Пошук нічого не атакує: зберігаємо результат для наступної дії.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Пояснення параметрів і виконання:**

- 2 - Ally, 12 - радіус. Решта: nearest=true, maxZ=FindVertical(), будь-яке body/hue, self виключено. Команда лише зберігає ціль, не атакує.

### Вказати кожну умову перед подальшою дією

```vb
SUB Main()
    # Тут nearest йде третім: порядок відрізняється від AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка IsDead виконана окремо. body задає тіла; bodyHue=-1 не обмежує їх hue. По одязі ця команда не класифікує.

### Знайти перший mobile з конкретним hue

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Приклад hue ТІЛА; замініть потрібним значенням.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # Зберігаємо для огляду/подальшого скрипту, атаки немає.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Пояснення параметрів і виконання:**

- Перший -1 відключає notoriety, другий -1 відключає body. false у третій позиції вимикає сортування; останній false виключає self. Hue одягу не перевіряється.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
