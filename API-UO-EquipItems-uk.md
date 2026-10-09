# UO.EquipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надягає одну річ або масив речей. Шар береться з wearable-даних, тому можна надягати речі з рюкзака.

## Точний синтаксис

```text
UO.EquipItems(Items:Any) -> Any
```

## Параметри

- `Items` — Обов’язковий ID або масив ID речей. Елементи — цілі числа або числові hex-рядки. Одиночний аргумент також приймає "lasttarget"/ім’я AddObject. DIM items[1] дає два елементи з індексами 0 і 1. Це речі, не шари й не type.

## Повертає

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Потрібні завантажені речі й вільна рука перетягування. Для зняття потрібен справжній рюкзак self, без заміни на GrabBag. Відсутні, знищені й непридатні речі дають відмову. UnequipItems не знімає чужі речі. Масив не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятого запиту перед наступним елементом; Disarm/Undress — після зайнятого шару. Прийняте зняття також дотримується DropDelay. Інші runtime не змінюються; зменшення пауз не скасовує правил сервера.
- Неправильна форма виклику, невідоме ім’я шару чи неперетворюване значення можуть спричинити помилку скрипту замість 0. Знімок спорядження містить лише завантажені дані. У ChangeAndConfirm layer=1 — права рука; для іншої речі передайте її справжній шар.
- Для масиву 1 означає прийняття всіх операцій; будь-яка відмова дає 0. Інші елементи обробляються, відкочування немає. Порожній масив дає 1 без дій. Disarm/Undress також дають 1, якщо потрібні шари вже порожні; часткова відмова дає 0.
- [UO.EquipItems](API-UO-EquipItems-uk) · [UO.UnequipItems](API-UO-UnequipItems-uk) · [UO.DressSpeed](API-UO-DressSpeed-uk) · [UO.DropDelay](API-UO-DropDelay-uk) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-uk)

### Внутрішні функції: від виклику до результату

Runtime розбирає ID і викликає bridge. Перевірка речі, шару, власника й надсилання відбуваються в ігровому потоці. EquipItem читає ItemData.Layer; GetLayer досі означає поточний шар. UnequipExpected перевіряє точний serial self і рюкзак. Відмова PickUp не кидає іншу річ із руки.

#### 1. ChangeEquipmentItems

Для масиву 1 означає прийняття всіх операцій; будь-яка відмова дає 0. Інші елементи обробляються, відкочування немає. Порожній масив дає 1 без дій. Disarm/Undress також дають 1, якщо потрібні шари вже порожні; часткова відмова дає 0.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ChangeEquipmentItems`.

#### 2. TryEquipItem

Runtime розбирає ID і викликає bridge. Перевірка речі, шару, власника й надсилання відбуваються в ігровому потоці. EquipItem читає ItemData.Layer; GetLayer досі означає поточний шар. UnequipExpected перевіряє точний serial self і рюкзак. Відмова PickUp не кидає іншу річ із руки.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TryEquipItem`.

#### 3. PickUp

У цьому ланцюжку PickUp отримує повну кількість предмета, перевіряє руку перетягування, стан персонажа й доступність речі, потім надсилає запит підняття. Загальний шлях миші також може відкрити вікно поділу стосу.

C# bool: true — локальне підняття прийнято (шлях миші може натомість відкрити вікно поділу), false — відмова; це не відповідь сервера.

Код проєкту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `PickUp`.

#### 4. Equip

Equip перевіряє утримувану wearable-річ, надсилає запит надягання та встановлює ItemHold.Dropped. TryEquipItem читає цей прапорець для результату UO-команди.

C# void: поверненого значення немає.

Код проєкту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `Equip`.




## Приклади

### EquipItems — Одна вибрана річ або шар

```vb
# EquipItems — Одна вибрана річ або шар
#
# Надягає одну річ або масив речей. Шар береться з wearable-даних, тому можна надягати речі з
# рюкзака.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # Спочатку виберіть відповідну річ у грі: lasttarget — її ID. Шар 1 у Equip/WearItem потребує
    # зброї правої руки. Unequip(1) знімає праву руку; Disarm/Undress мають фіксовані шари.
    # Автоматичних повторів після відмови немає.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.EquipItems(item)
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку виберіть відповідну річ у грі: lasttarget — її ID. Шар 1 у Equip/WearItem потребує зброї правої руки. Unequip(1) знімає праву руку; Disarm/Undress мають фіксовані шари. Автоматичних повторів після відмови немає.

### EquipItems — Дві речі та збережені ID

```vb
# EquipItems — Дві речі та збережені ID
#
# Надягає одну річ або масив речей. Шар береться з wearable-даних, тому можна надягати речі з
# рюкзака.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # 0x0F5E — приклад меча, 0x1B76 — щита. FindType шукає завантажені речі рюкзака, ASC перетворює
    # hex-ID. Для зняття читаються власні поточні шари. За відсутньої потрібної речі сценарій
    # завершується. Масив містить два ID, кожна річ переноситься цілком.

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.EquipItems(items)
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0F5E — приклад меча, 0x1B76 — щита. FindType шукає завантажені речі рюкзака, ASC перетворює hex-ID. Для зняття читаються власні поточні шари. За відсутньої потрібної речі сценарій завершується. Масив містить два ID, кожна річ переноситься цілком.

### EquipItems — Повна функція з обмеженим очікуванням

```vb
# EquipItems — Повна функція з обмеженим очікуванням
#
# Надягає одну річ або масив речей. Шар береться з wearable-даних, тому можна надягати речі з
# рюкзака.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # ChangeAndConfirm викликає команду один раз, потім до 20 разів перевіряє фактичний стан із
    # паузою 100 мс. 1 — потрібний стан побачено, 0 — відмова або час вичерпано. Це результат
    # помічника, не нова вбудована команда. Сам виклик операції теж може тривати певний час.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.EquipItems(item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Пояснення параметрів і виконання:**

- ChangeAndConfirm викликає команду один раз, потім до 20 разів перевіряє фактичний стан із паузою 100 мс. 1 — потрібний стан побачено, 0 — відмова або час вичерпано. Це результат помічника, не нова вбудована команда. Сам виклик операції теж може тривати певний час.

---

[ru](API-UO-EquipItems) · [en](API-UO-EquipItems-en) · [uk](API-UO-EquipItems-uk) · [de](API-UO-EquipItems-de) · [fr](API-UO-EquipItems-fr) · [it](API-UO-EquipItems-it) · [es](API-UO-EquipItems-es) · [zh-tw](API-UO-EquipItems-zh-tw) · [ja](API-UO-EquipItems-ja) · [ko](API-UO-EquipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
