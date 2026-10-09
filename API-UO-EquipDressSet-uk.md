# UO.EquipDressSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Альтернативне ім’я DressSavedSet для того самого безіменного набору.

## Точний синтаксис

```text
UO.EquipDressSet() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Фактично Integer Boolean: 1 = TRUE — усі потрібні запити прийнято локально або шари вже збігаються; 0 = FALSE — немає набору, з’єднання чи є відмова. Реєстрація Any допускає Integer. Це не ID, кількість чи підтвердження сервера.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Одяг: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; зброя: 1 і 2. Волосся, борода, рюкзак, верхова істота й банк виключені.
- Зберігаються serial завантажених власних надягнених речей. Те саме ім’я перезаписується. Збережений порожній шар під час відновлення звільняється в рюкзак; повністю порожній набір знімає речі своїх шарів.
- Набір належить стану runtime. Команда не створює файл і не гарантує перенесення в інший профіль чи runtime. Збереження загального стану клієнта — окремий механізм.
- Збіг ID пропускається без use/pickup. Зниклу річ не замінює схожий type. Відмова не скасовує успішного й не зупиняє наступні спроби. Потрібні з’єднання, завантажені речі та справжній рюкзак для зняття.
- UO.Set("equipfordress", 0) — використання речі, початковий режим; ненульове значення — pickup/equip. Обидва перевіряють wearable-шар. Надягнена річ повторно не перемикається. DressSpeed — після прийнятого запиту, при знятті також DropDelay.
- Dress/Arm повертають Unit навіть при відмові. Повідомлення про прийняття не є відповіддю сервера. Перевіряйте шари з обмеженим очікуванням.
- [UO.SetDress](API-UO-SetDress-uk) · [UO.Dress](API-UO-Dress-uk) · [UO.DressSavedSet](API-UO-DressSavedSet-uk) · [UO.SetArm](API-UO-SetArm-uk) · [UO.Arm](API-UO-Arm-uk) · [UO.DressSpeed](API-UO-DressSpeed-uk)

### Внутрішні функції: від виклику до результату

SetEquip читає GetEquips і записує знімок. Equip порівнює шари, отримує прийняття від EquipSavedItem чи точного UnequipItem та підсумовує відмови. Надсилання не є підтвердженням сервера.

#### 1. Equip

Альтернативне ім’я DressSavedSet для того самого безіменного набору.

Фактично Integer Boolean: 1 = TRUE — усі потрібні запити прийнято локально або шари вже збігаються; 0 = FALSE — немає набору, з’єднання чи є відмова. Реєстрація Any допускає Integer. Це не ID, кількість чи підтвердження сервера.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0) — використання речі, початковий режим; ненульове значення — pickup/equip. Обидва перевіряють wearable-шар. Надягнена річ повторно не перемикається. DressSpeed — після прийнятого запиту, при знятті також DropDelay.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `EquipSavedItem`.

#### 3. UnequipItem

Збіг ID пропускається без use/pickup. Зниклу річ не замінює схожий type. Відмова не скасовує успішного й не зупиняє наступні спроби. Потрібні з’єднання, завантажені речі та справжній рюкзак для зняття.

Integer Boolean: 1 = TRUE — локально прийнято, 0 = FALSE — відмова. Це не підтвердження сервера, ID чи кількість. Сервер може відмовити пізніше; перевірте фактичне спорядження після відповіді.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnequipItem`.




## Приклади

### Пряме використання

```vb
# Пряме використання
#
# Альтернативне ім’я DressSavedSet для того самого безіменного набору.
#
# Фактично Integer Boolean: 1 = TRUE — усі потрібні запити прийнято локально або шари вже
# збігаються; 0 = FALSE — немає набору, з’єднання чи є відмова. Реєстрація Any допускає Integer.
# Це не ID, кількість чи підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # Набір має бути збережений раніше в цьому runtime. Збереження перед кожним відновленням
    # перепише ціль поточними речами.

    RETURN UO.EquipDressSet()
END SUB
```

**Пояснення параметрів і виконання:**

- Набір має бути збережений раніше в цьому runtime. Збереження перед кожним відновленням перепише ціль поточними речами.

### Імена та режим запиту

```vb
# Імена та режим запиту
#
# Альтернативне ім’я DressSavedSet для того самого безіменного набору.
#
# Фактично Integer Boolean: 1 = TRUE — усі потрібні запити прийнято локально або шари вже
# збігаються; 0 = FALSE — немає набору, з’єднання чи є відмова. Реєстрація Any допускає Integer.
# Це не ID, кількість чи підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # Ненульовий equipfordress — pickup/equip; 350 — мс DressSpeed. Налаштування залишаються.
    # Остаточне рішення приймає сервер.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.EquipDressSet()
END SUB
```

**Пояснення параметрів і виконання:**

- Ненульовий equipfordress — pickup/equip; 350 — мс DressSpeed. Налаштування залишаються. Остаточне рішення приймає сервер.

### Повний допоміжний сценарій

```vb
# Повний допоміжний сценарій
#
# Альтернативне ім’я DressSavedSet для того самого безіменного набору.
#
# Фактично Integer Boolean: 1 = TRUE — усі потрібні запити прийнято локально або шари вже
# збігаються; 0 = FALSE — немає набору, з’єднання чи є відмова. Реєстрація Any допускає Integer.
# Це не ID, кількість чи підтвердження сервера.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # lasttarget — річ зі збереженого набору. Шар 3 — взуття, 1 — права рука. AwaitSlot: до 20
    # перевірок з паузою 100 мс, без повторного запиту. Підтверджується одна річ, не весь набір.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.EquipDressSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Пояснення параметрів і виконання:**

- lasttarget — річ зі збереженого набору. Шар 3 — взуття, 1 — права рука. AwaitSlot: до 20 перевірок з паузою 100 мс, без повторного запиту. Підтверджується одна річ, не весь набір.

---

[ru](API-UO-EquipDressSet) · [en](API-UO-EquipDressSet-en) · [uk](API-UO-EquipDressSet-uk) · [de](API-UO-EquipDressSet-de) · [fr](API-UO-EquipDressSet-fr) · [it](API-UO-EquipDressSet-it) · [es](API-UO-EquipDressSet-es) · [zh-tw](API-UO-EquipDressSet-zh-tw) · [ja](API-UO-EquipDressSet-ja) · [ko](API-UO-EquipDressSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
