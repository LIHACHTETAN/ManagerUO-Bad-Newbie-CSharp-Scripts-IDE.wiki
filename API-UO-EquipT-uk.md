# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить річ вказаного graphic/type у рюкзаку і намагається надіти її на заданий шар персонажа. Наприклад, дозволяє озброїтися кинджалом без збереженого serial. Команда не вибирає тіло персонажа: 0x0190/0x0191 тут не підходять як приклади зброї.

## Імена та номери шарів

| Номер | Допустимі строкові імена |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

Ім'я, що розпізнається, не робить шар придатним для надягання довільної речі. Invalid (0) відхиляється; шари магазину, банку, волосся та маунта не є звичайними слотами зброї. Для екіпірування річ повинна мати відповідні дані wearable/layer.

## Точний синтаксис

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Параметри

- `layer` — Шар екіпіровки. Рядок "Rhand" - права рука (1), "Lhand" - ліва рука (2); числовий номер також допустимо. Усі імена, що розпізнаються, наведені в таблиці шарів. Рядок "1" не замінює число 1: невідоме рядкове ім'я викликає помилку. Вибирайте реальний прошарок самої речі: команда не змінює її допустимий слот.
- `type` — Один graphic предмета, наприклад 0x0F51 - кинджал. Це не serial конкретної речі та не graphic тіла mobile. Число або числове hex-рядок. Колір не вдається: шукається будь-який hue; пошук рекурсивно включає завантажені вкладені контейнери рюкзака. -1/0xFFFF як wildcard пошуку тут практично марні для вибору зброї: буде взято першу річ, яка може не відповідати шару.

## Повертає

Результат залежить від видів аргументів. Два точні Integer (наприклад, 1, 0x0F51) вибирають форму Equipt і повертають Integer 1/TRUEякщо клієнт прийняв дію екіпірування, інакше 0/FALSE. При рядковому layer або type використовується загальна форма EquipT з результатом Unit: значення немає, не надавайте виклик змінної. Регістр літер команди форму не перемикає. Жодна форма не чекає на підтвердження сервера; перевірити вже одягнуту річ можна через ObjAtLayer і GetType.

## Поведінка

- Обидва аргументи є обов'язковими. Спершу FindType шукає річ у рюкзаку, потім Equip перевіряє її придатність. Пошук оновлює загальні результати FindItem/FindCount/GetFoundItems. При кількох збігах вибирається перша потрібна для пошуку річ; окремого вибору за якістю, hue чи імені немає.
- Клієнт перевіряє wearable-прапор, фактичний шар речі (1..29) та можливість підняти її. Предмет має бути завантажений. Сервер додатково вирішує, чи дозволено його надіти; прийнятий локальний запит не доводить успіху.
- За відсутності речі форма Unit виводить повідомлення No item found; Чисельна форма повертає 0. За необхідності підібрати конкретну річ за кольором/serial використовуйте окремі FindType та Equip. [UO.Equip](API-UO-Equip-uk) приймає ID знайденої речі.
- В очікуванні відповіді не запускайте одночасно інше перенесення предметів. Перевіряйте зміну шару, а не повторюйте дію нескінченно.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. EquipT

Загальна форма перетворює type, шукає його в backpack та перетворює ім'я/номер layer.

Виклик завершує Unit; результат bridge.Equip не передається скрипту.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Форма Integer/Integer виконує той же пошук та повертає результат bridge.Equip.

Немає предмета - 0; Знайдений serial сам результатом цієї команди не є.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Перевіряє wearable, шар речі, потім піднімає та відправляє екіпірування.

1 означає прийняту локальну дію, а не підтверджену відповідь сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

Нижче повна функція користувача з обмеженим очікуванням. Це приклад скрипту, не окрема інтегрована команда.


## Приклади

### Надіти кинжал по рядковому імені шару

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - шар 1. 0x0F51 - graphic кинджала в рюкзаку.
        # Рядкова форма повертає Unit: виклик окремим рядком.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок Rhand вибирає шар правої руки. Кинжал має бути доступний у завантаженому рюкзаку. Колір будь-який; кількість аргументів завжди два.

### Обробити відмову числової форми

```vb
SUB Main()
    # Обидва аргументи Integer: доступний результат 1/0.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # Сервер може надіслати підтвердження пізніше.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1 - шар, 0x0F51 - type. FALSE еквівалентно 0 тільки для числової форми результату. 300 мс - коротке очікування прикладу; відсутність речі після нього не доводить остаточну відмову сервера.

### Повна функція: одягнути та дочекатися потрібного type

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 задає максимум очікування в мілісекундах. Перевірка кожні 50 мс не надсилає повторне екіпірування. TRUE цієї функції користувача означає, що клієнт вже бачить потрібний type на шарі; це більш сильна перевірка, ніж прийняття запиту, що повертається Equipt.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- timeoutMs=2000 задає максимум очікування в мілісекундах. Перевірка кожні 50 мс не надсилає повторне екіпірування. TRUE цієї функції користувача означає, що клієнт вже бачить потрібний type на шарі; це більш сильна перевірка, ніж прийняття запиту, що повертається Equipt.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
