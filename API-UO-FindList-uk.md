# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає завантажені предмети або mobiles за кількома type/hue. Повертає перший serial рядком та зберігає весь упорядкований результат для FindItem, FindCount та GetFoundItems.

## Точний синтаксис

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Параметри

- `list` — Ім'я непустого набору AddFindList; або плаский масив числових type; або рядок типів з роздільниками |, кома, точка з комою або пробіл, наприклад "0x0EED|0x0F7A". Масив/рядок типів використовують будь-який hue. Пари [type,hue] всередині масиву не підтримуються; для hue створіть іменований набір. Порядок записів визначає пріоритет. Graphic/type предмета чи body mobile, а чи не його serial. Зазвичай Integer 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type під час пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `container` — За замовчуванням -1: речі, чий кореневий контейнер – персонаж (у тому числі вкладені сумки та екіпірування). "my" = -1. ground, "ground", UO.Ground(), числові 0 або 1 вибирають світ: предмети на землі та mobiles, крім self. "backpack" або serial контейнера >1 шукають лише прямий вміст, без рекурсії. Об'єктний аліас дозволяється як serial; невірний аліас може дати 0, тому перевірте його через GetSerial заздалегідь.
- `distance` — Невід'ємний радіус клітин max(abs(dx),abs(dy)); діагональ - одна клітина. Виконує пошук ground; прямий вміст контейнера на відстані не обмежується. За замовчуванням та за негативного аргументу береться UO.FindDistance(). 0 - ті ж X/Y.
- `notoriety` — За замовчуванням -1будь-який код. Одне число, рядок "5|6" або плоский масив чисел задають дозволені коди mobiles; при такому фільтрі Items виключено. Коди: 0 невідомо, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; сенс відносин ставить сервер. Порожня маска/any/-1 без конкретних кодів не обмежує. При змішуванні wildcard і коди конкретних кодів залишаються обмеженням. Нечислові токени ігноруються поруч із коректними; маска тільки з помилкових токенів не знаходить нічого.
- `nearest` — Типово FALSE. FALSE/0: спочатку пріоритет запису list, потім менший serial. TRUE/1: спочатку відстань, потім пріоритет запису, потім serial. Це порядок, а чи не додатковий фільтр.
- `maxZ` — Допустима абсолютна відмінність Z від персонажа включно. За умовчанням або за негативного аргументу використовується UO.FindVertical(); 0 допускає лише однакову Z. Для явного контейнера serial >1 береться Z завантаженого контейнера (якщо його немає - Z речі); для решти режимів - Z кандидата. Координати речі у gump не є висотою світу.
- `includeIgnored` — За замовчуванням FALSE: serial із Ignore цього runtime виключаються. TRUE/1 включає їх лише в цей пошук і не очищає Ignore.

## Повертає

String: hex-serial першого результату (наприклад "0x40000011") або порожній рядок "" за відсутності збігів. Це ID, не type, кількість і не Boolean: перевіряйте result <> "", а не result = TRUE. При нормальному непустому запиті FindItem зберігає той самий ID числом, FindCount() - число distinct об'єктів, GetFoundItems() - масив їх числових serial.

## Поведінка

- Від 1 до 7 позиційних аргументів; пропускати можна лише хвіст. Щоб встановити maxZ, явно передайте попередні аргументи. Пошук синхронний за локально завантаженим станом: не відкриває контейнер, не підвантажує вміст, не перевіряє лінію огляду/доступність та не атакує.
- Кожен об'єкт включається один раз, навіть якщо збігся з кількома правилами. Його пріоритет - перший збіг запис. Невідоме ім'я намагається розбиратися як рядок типів; нечитаний type/hue викликає помилку перетворення.
- Непустий запит очищає попередні FindItem/FindCount/GetFoundItems до відбору; відсутність збігів залишає порожні результати. Виняток: порожній масив або порожній рядок list повертають "" до звернення до пошуку та зберігають попередні результати. Не рахуйте FindCount після такого виклику новим результатом.
- Зміна ухвал AddFindList/ClearFindList/DeleteFindList не змінює вже знайдений набір. Інший пошук у цьому runtime замінює FindItem та загальний масив, тому зберігайте GetFoundItems перед вкладеним пошуком.
- Визначення перебувають у стані цього скриптового runtime. Самостійний інший runtime має власний набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал 0x0EED зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. CompactFindList

Дозволяє іменований список або розбирає типи, підставляє defaults; перетворює контейнер та маску notoriety.

Передає окремі масиви type/hue та всі обмеження у bridge.FindList; serial перетворює на hex-рядок.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Збирає дозволені коди; invalid-only маска отримує спеціальний негативний маркер.

Цей маркер має означати відсутність збігів, а чи не пошук без обмежень.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Скидає попередні результати, перевіряє type/hue, контейнер, Ignore, дистанцію, Z та notoriety.

Відбирає лише завантажені об'єкти; invalid-only маска відразу залишає порожній результат.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Розрізняє корінь власного інвентарю, землю та прямий вміст зазначеного контейнера.

Радіус застосовується як ground.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

Після сортування записує збігаються serial та кількість одиниць у загальний результат.

Перший serial визначає значення, що повертається; дублікати об'єктів не додаються.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

BASIC-помічник нижче показує налаштування та використання результату; обхід внутрішніх колекцій світу залишається усередині клієнта.


## Приклади

### Вибрати ресурс за пріоритетом та перенести один стос

```vb
SUB BuildLoot()
    # Очищення лише нашого набору запобігає дублікатам при повторному виклику.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: вся вибрана стопка. Сервер перевіряє можливість перенесення.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- При FALSE золото має пріоритет над другим type навіть за більшої дистанції. Радіус 2 та maxZ=5 обмежують кандидатів; вони гарантують право підняти річ.
- Це реальна ігрова дія: переноситься лише перший знайдений об'єкт. Результат MoveItem означає підтвердження сервером всього переміщення.

### Зберегти найближчого mobile із двох notoriety

```vb
SUB Main()
    # Рядок типів без іменованого списку, будь-який hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Сім параметрів: два body, світ, радіус 12, коди 5 або 6, найближчий першим, різниця Z не більше за 10, ігноровані виключені. Тут лише вибір та збереження; атакуючий скрипт повинен окремо перевірити відповідні умови.

### Порахувати запаси кількох типів з масиву

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> кількість саме цієї стопки.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- DIM types [1] створює індекси 0 і 1 в цьому двигуні. Підсумовуються одиниці двох видів, а чи не число стосів. backpack обмежений прямим вмістом; вкладені сумки сюди не входять.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
