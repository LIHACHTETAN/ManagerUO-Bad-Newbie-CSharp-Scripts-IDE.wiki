# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.

## Точний синтаксис

```text
UO.EquipLastWeapon() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Bridge зберігає _lastRightHand та _lastLeftHand. Ненульовий правий serial передається Equip(OneHanded), ненульовий лівий - Equip(TwoHanded). Порожні записи пропускаються. Це два можливі запити, а не підтверджене атомарне відновлення сервером.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Запитує повторне екіпірування останніх збережених предметів правої та лівої руки. У цій стадії викликаються `EquipLastWeapon`. Bridge зберігає _lastRightHand та _lastLeftHand. Ненульовий правий serial передається Equip(OneHanded), ненульовий лівий - Equip(TwoHanded). Порожні записи пропускаються. Це два можливі запити, а не підтверджене атомарне відновлення сервером.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

Метод `EquipLastWeapon` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `EquipLastWeapon`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Відновити зброю

```vb
# Відновити зброю
#
# Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Використовуються лише збережені bridge рук serial.

    # Використовуються лише збережені bridge рук serial.
    UO.EquipLastWeapon()
END SUB
```

**Пояснення параметрів і виконання:**

- Використовуються лише збережені bridge рук serial.

### За наявності з'єднання

```vb
# За наявності з'єднання
#
# Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перевірка з'єднання виконується перед надсиланням запитів.

    # Перевірка з'єднання виконується перед надсиланням запитів.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка з'єднання виконується перед надсиланням запитів.

### Процедура відновлення

```vb
# Процедура відновлення
#
# Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.
#
# Unit — значення, що повертається, немає.

SUB RestoreWeapons()
    # Не повертає підтвердження екіпірування.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Цілком оголошений helper викликає одне відновлення набору рук.

    RestoreWeapons()
END SUB
```

**Пояснення параметрів і виконання:**

- Цілком оголошений helper викликає одне відновлення набору рук.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
