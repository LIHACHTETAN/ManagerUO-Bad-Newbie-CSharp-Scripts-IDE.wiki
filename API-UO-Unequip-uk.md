# UO.Unequip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знімає власну річ з указаного шару в рюкзак.

## Точний синтаксис

```text
UO.Unequip(Layer:Any) -> Any
UO.Unequip(layer:String) -> Integer
```

## Параметри

- `layer` — Номер шару: 1 — права рука, 2 — ліва. Equip та Unequip також приймають назви, наприклад "Rhand"; WearItem — числовий шар. Він має відповідати wearable-шару речі; це не graphic і не ID.
- `Layer` — Номер шару: 1 — права рука, 2 — ліва. Equip та Unequip також приймають назви, наприклад "Rhand"; WearItem — числовий шар. Він має відповідати wearable-шару речі; це не graphic і не ID.

## Повертає

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Потрібні завантажені речі й вільна рука перетягування. Для зняття потрібен справжній рюкзак self, без заміни на GrabBag. Відсутні, знищені й непридатні речі дають відмову. UnequipItems не знімає чужі речі. Масив не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятого запиту перед наступним елементом; Disarm/Undress — після зайнятого шару. Прийняте зняття також дотримується DropDelay. Інші runtime не змінюються; зменшення пауз не скасовує правил сервера.
- Неправильна форма виклику, невідоме ім’я шару чи неперетворюване значення можуть спричинити помилку скрипту замість 0. Знімок спорядження містить лише завантажені дані. У ChangeAndConfirm layer=1 — права рука; для іншої речі передайте її справжній шар.
- [UO.EquipItems](API-UO-EquipItems-uk) · [UO.UnequipItems](API-UO-UnequipItems-uk) · [UO.DressSpeed](API-UO-DressSpeed-uk) · [UO.DropDelay](API-UO-DropDelay-uk) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-uk)

### Внутрішні функції: від виклику до результату

Runtime розбирає ID і викликає bridge. Перевірка речі, шару, власника й надсилання відбуваються в ігровому потоці. EquipItem читає ItemData.Layer; GetLayer досі означає поточний шар. UnequipExpected перевіряє точний serial self і рюкзак. Відмова PickUp не кидає іншу річ із руки.

#### 1. Unequip

Знімає власну річ з указаного шару в рюкзак.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Unequip`.

#### 2. UnequipExpected

Runtime розбирає ID і викликає bridge. Перевірка речі, шару, власника й надсилання відбуваються в ігровому потоці. EquipItem читає ItemData.Layer; GetLayer досі означає поточний шар. UnequipExpected перевіряє точний serial self і рюкзак. Відмова PickUp не кидає іншу річ із руки.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnequipExpected`.

#### 3. PickUp

У цьому ланцюжку PickUp отримує повну кількість предмета, перевіряє руку перетягування, стан персонажа й доступність речі, потім надсилає запит підняття. Загальний шлях миші також може відкрити вікно поділу стосу.

C# bool: true — локальне підняття прийнято (шлях миші може натомість відкрити вікно поділу), false — відмова; це не відповідь сервера.

Код проєкту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `PickUp`.

#### 4. DropItem

DropItem перевіряє утримуваний serial і призначення, надсилає запит та встановлює ItemHold.Dropped. TryMoveItemRequest перевіряє результат; UnequipExpected використовує його для відповіді 1/0.

C# void: поверненого значення немає.

Код проєкту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `DropItem`.




## Приклади

### Unequip — Одна вибрана річ або шар

```vb
# Unequip — Одна вибрана річ або шар
#
# Знімає власну річ з указаного шару в рюкзак.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.

SUB Main()
    # Спочатку виберіть відповідну річ у грі: lasttarget — її ID. Шар 1 у Equip/WearItem потребує
    # зброї правої руки. Unequip(1) знімає праву руку; Disarm/Undress мають фіксовані шари.
    # Автоматичних повторів після відмови немає.

    RETURN UO.Unequip(1)
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку виберіть відповідну річ у грі: lasttarget — її ID. Шар 1 у Equip/WearItem потребує зброї правої руки. Unequip(1) знімає праву руку; Disarm/Undress мають фіксовані шари. Автоматичних повторів після відмови немає.

### Unequip — Дві речі та збережені ID

```vb
# Unequip — Дві речі та збережені ID
#
# Знімає власну річ з указаного шару в рюкзак.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.

SUB Main()
    # 0x0F5E — приклад меча, 0x1B76 — щита. FindType шукає завантажені речі рюкзака, ASC перетворює
    # hex-ID. Для зняття читаються власні поточні шари. За відсутньої потрібної речі сценарій
    # завершується. Масив містить два ID, кожна річ переноситься цілком.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Unequip(1)
    VAR secondOk = UO.Unequip(2)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0F5E — приклад меча, 0x1B76 — щита. FindType шукає завантажені речі рюкзака, ASC перетворює hex-ID. Для зняття читаються власні поточні шари. За відсутньої потрібної речі сценарій завершується. Масив містить два ID, кожна річ переноситься цілком.

### Unequip — Повна функція з обмеженим очікуванням

```vb
# Unequip — Повна функція з обмеженим очікуванням
#
# Знімає власну річ з указаного шару в рюкзак.
#
# Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження
# сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після
# відповіді.

SUB Main()
    # ChangeAndConfirm викликає команду один раз, потім до 20 разів перевіряє фактичний стан із
    # паузою 100 мс. 1 — потрібний стан побачено, 0 — відмова або час вичерпано. Це результат
    # помічника, не нова вбудована команда. Сам виклик операції теж може тривати певний час.

    VAR item = UO.ObjAtLayerEx(1, UO.Self())
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF UO.ObjAtLayerEx(layer, UO.Self()) <> item THEN
        RETURN 0
    END IF
    IF NOT UO.Unequip(layer) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = 0 THEN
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

[ru](API-UO-Unequip) · [en](API-UO-Unequip-en) · [uk](API-UO-Unequip-uk) · [de](API-UO-Unequip-de) · [fr](API-UO-Unequip-fr) · [it](API-UO-Unequip-it) · [es](API-UO-Unequip-es) · [zh-tw](API-UO-Unequip-zh-tw) · [ja](API-UO-Unequip-ja) · [ko](API-UO-Unequip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
