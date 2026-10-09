# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить одного найближчого завантаженого персонажа/істота за спільними рядковими фільтрами. Самого гравця виключає.

## Точний синтаксис

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Параметри

- `stateFilter` — Зазвичай all/alive/dead; необов'язковий. Всі аргументи в реалізації є рядками фільтрів, тому можна об'єднати кілька слів в одному аргументі.
- `rangeFilter` — Зазвичай all / near (0..4) / medium (5..9) / far (від 10 до загального радіусу). Числовий радіус у цій позиції не приймається; загальна межа змінюється через UO.FindDistance(value).
- `verticalFilter` — all/above/below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. Це не поверх і не числовий допуск Z.
- `directionOrKind` — Четверта позиція форми з чотирма аргументами: all, north/south/east/west або human/npc/mob. Може бути складовим рядком.
- `directionFilter` — Четверта позиція форми з п'ятьма аргументами: all або порівняння X/Y north/south/east/west. Це розташування щодо self, а не напрямок погляду.
- `kindFilter` — П'ята позиція: all/human/npc/mob. human включає чоловічі та жіночі тіла: 0x0190 — чоловік-людина, 0x0191 — жінка-людина, а також стандартні тіла ельфів/горгулій та привидів. Повний перелік: [human](API-human). npc - IsNpc і human; mob - IsNpc і НЕ human. Слова monster та female не приймаються.

## Повертає

Integer: serial одного mobile, або 0, якщо збігів немає. Це не кількість, не масив, не type та не Boolean. Перевірка found <> 0 означає наявність результату; порівняння found = TRUE порівнювало б ID з 1 і тут не так.

## Поведінка

- Застосовується в UO.FindMobile: від 0 до аргументів 5. Пропущені хвостові аргументи дорівнюють all. Кожен аргумент може містити одне слово або кілька слів, розділених пробілом, табуляцією, комою, крапкою з комою, | або +. Усі умови поєднуються через AND; символ | тут означає OR.
- Пошук переглядає тільки завантажені mobiles, виключає self та обмежує відстань величиною max(1, UO.FindDistance()). Відстань вимірюється за правилом max(abs(dx), abs(dy)); діагональна клітина вважається однією. Для об'єктів, що рухаються, дистанція може враховувати чергу кроків, а порівняння X/Y/Z читають поточні координати.
- З потрібних вибирається найближчий; при рівній дистанції – менший serial. Повертається Integer serial або 0, а не true/false, кількість або масив.
- UO.FindMobile не змінює FindItem/FindCount/GetFoundItems, не застосовує Ignore та UO.FindVertical, не перевіряє видимість, прохідність чи лінію огляду. Він не виконує переміщення, вибір target або завантаження віддалених об'єктів.
- Числові радіуси/Z/напрями, слова monster, northeast, northwest, southeast, southwest не є фільтрами. Невідоме слово викликає помилку під час перевірки кандидата; якщо кандидатів немає, ця ділянка може не виконатися. Для діагональної області поєднуйте north east тощо; для числової перевірки використовуйте властивості знайдених об'єктів або UO.GetMobiles().

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. AddFilterValue

Реєструє читання bare-імені без дужок.

Повертає String з написанням імені у нижньому регістрі. Це рядок-селектор, а не процедура, що запускається.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Доповнює відсутні аргументи значенням all; отримує список mobiles, координати self та FindDistance.

Виключає self та кандидатів за горизонтальним кордоном.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Розбиває рядки по розділах, що підтримуються.

Порожній рядок замінюється на all. Видає послідовність слів для перевірки одного кандидата.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Перевіряє стан, дистанцію, Z, X/Y та вид тіла.

Кожен кандидат має задовольнити всі слова. above/below порівнюють висоти строго, near/medium/far мають фіксовані межі.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile використовує стандартне сортування LINQ на відстані та ThenBy на serial.

FirstOrDefault бере перший serial. Порожня вибірка дає Integer 0. Це стандартні операції C#, не команди BASIC.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

Послідовність пошуку можна побачити у повністю наведеному помічнику FindAndDescribe нижче. Це обгортка користувача над реальною командою, а не обіцянка доступу до всіх внутрішніх методів.


## Приклади

### Пошук та перевірка результату

```vb
SUB Main()
    # Висота об'єкта строго більша за Z персонажа. Рівна Z не підходить.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found - ID, а не graphic/type і не логічне значення.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Пояснення параметрів і виконання:**

- Передано all, all, above: Висота об'єкта строго більша за Z персонажа. Рівна Z не підходить.
- 0 обробляється до читання властивостей. Print показує ID, ім'я та висоти; ніяка ігрова дія не запускається.

### Поєднання умов з тимчасовим радіусом

```vb
SUB Main()
    # Радіус загальний для FindMobile; зберігаємо налаштування скрипта.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Пояснення параметрів і виконання:**

- 18 - зовнішня межа; alive, near, all, all, mob визначає спільні умови. near залишається діапазоном до 4, medium - 5..9, far - від 10.
- Finally повертає колишній радіус при звичайному завершенні або оброблюваної помилки. Скрипт не розширює завантаження світу.

### Повна функція для складеного фільтра

```vb
SUB Main()
    # Пробіл поєднує умови через AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters — рядок, наприклад, "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Пояснення параметрів і виконання:**

- У helper передається рядок "north east". Це кілька умов одного запиту, а чи не послідовний пошук різних цілей.
- FindAndDescribe оголошена повністю. Вона повертає ID/0, не змінюючи target чи персонажа.

### Знайти істоту та окремо перевірити точну дистанцію

```vb
SUB Main()
    # Цей виклик шукає найближчого живого нелюдського NPC.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # Число 2 – умова BASIC, а не рядковий фільтр FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- alive/all/all/all/mob — п'ять позицій, що підтримуються. Дистанція 2 перевіряється після отримання найближчого результату.
- Такий скрипт не перевіряє шлях до істоти і починає рух.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
