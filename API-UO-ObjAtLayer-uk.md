# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Знаходить предмет на вказаному прошарку екіпірування власного персонажа.

## Точний синтаксис

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Параметри

- `layer` — Один обов'язковий аргумент: число шару 1..29 або рядкове ім'я зі списку нижче. Число 0 та ім'я Invalid дають 0. Регістр і пробіли імені ігноруються. Невідоме ім'я рядка викликає помилку скрипта; Чисельний рядок "1" не замінює число 1.
- `LayerType` — Один обов'язковий аргумент: число шару 1..29 або рядкове ім'я зі списку нижче. Число 0 та ім'я Invalid дають 0. Регістр і пробіли імені ігноруються. Невідоме ім'я рядка викликає помилку скрипта; Чисельний рядок "1" не замінює число 1.

## Повертає

Числова форма повертає Integer - serial предмета, або 0 для порожнього/неприпустимого шару. Рядкова форма повертає String виду "0x40001001", якщо предмет знайдений, інакше Integer 0. Це ID предмета, а не номер шару, graphic/type або кількість. Метадані Any рядкової форми відображають два можливі типи результату.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Перевіряються дані екіпіровки self. Команда не відкриває сумку, не надягає предмет та не надсилає запит огляду.
- Числа поза 1..29 дають 0 без перетворення за модулем 256; наприклад, 257 не може вибрати праву руку.
- Всі числові шари, що підтримуються, і рядкові імена:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ObjAtLayer

Знаходить предмет на вказаному прошарку екіпірування власного персонажа.

Зареєстровані форми:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 3. GetObject

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Перевіряються дані екіпіровки self. Команда не відкриває сумку, не надягає предмет та не надсилає запит огляду.

Перевірений фрагмент C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 4. GetObject

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Числа поза 1..29 дають 0 без перетворення за модулем 256; наприклад, 257 не може вибрати праву руку.

Перевірений фрагмент C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 5. GetObject

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Всі числові шари, що підтримуються, і рядкові імена:

Перевірений фрагмент C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 6. GetObject

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Перевірений фрагмент C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; функція `GetObject`.

#### 7. ObjAtLayer

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Перевірений фрагмент C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ObjAtLayer`.

Числова форма повертає Integer - serial предмета, або 0 для порожнього/неприпустимого шару. Рядкова форма повертає String виду "0x40001001", якщо предмет знайдений, інакше Integer 0. Це ID предмета, а не номер шару, graphic/type або кількість. Метадані Any рядкової форми відображають два можливі типи результату.


## Приклади

### Предмет у правій руці на ім'я шару

```vb
# Предмет у правій руці на ім'я шару
#
# Знаходить предмет на вказаному прошарку екіпірування власного персонажа.
#
# Числова форма повертає Integer - serial предмета, або 0 для порожнього/неприпустимого шару.
# Строкова форма повертає String виду "0x40001001", якщо предмет знайдений, інакше Integer 0. Це
# ID предмета, а не номер шару, graphic/type або кількість. Метадані Any рядкової форми
# відображають два можливі типи результату.

SUB Main()
    # Rhand вибирає шар 1. При успіху hand - hex-рядок; за відсутності - число 0.
    # STR дозволяє вивести обидва можливі типи. Результат не можна приймати за зброю graphic.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Rhand вибирає шар 1. При успіху hand - hex-рядок; за відсутності - число 0.
- STR дозволяє вивести обидва можливі типи. Результат не можна приймати за зброю graphic.

### Числовий шар та властивості предмета

```vb
# Числовий шар та властивості предмета
#
# Знаходить предмет на вказаному прошарку екіпірування власного персонажа.
#
# Числова форма повертає Integer - serial предмета, або 0 для порожнього/неприпустимого шару.
# Строкова форма повертає String виду "0x40001001", якщо предмет знайдений, інакше Integer 0. Це
# ID предмета, а не номер шару, graphic/type або кількість. Метадані Any рядкової форми
# відображають два можливі типи результату.

SUB Main()
    # Число 2 вибирає TwoHanded. Ця форма завжди повертає Integer.
    # Exists перевіряє, що предмет доступний читання його властивостей. GetGraphic повертає окремий
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Число 2 вибирає TwoHanded. Ця форма завжди повертає Integer.
- Exists перевіряє, що предмет доступний читання його властивостей. GetGraphic повертає окремий type.

### Отримати рюкзак та перевірити неприпустимий шар

```vb
# Отримати рюкзак та перевірити неприпустимий шар
#
# Знаходить предмет на вказаному прошарку екіпірування власного персонажа.
#
# Числова форма повертає Integer - serial предмета, або 0 для порожнього/неприпустимого шару.
# Строкова форма повертає String виду "0x40001001", якщо предмет знайдений, інакше Integer 0. Це
# ID предмета, а не номер шару, graphic/type або кількість. Метадані Any рядкової форми
# відображають два можливі типи результату.

SUB Main()
    # 21 - шар Backpack; результат 0 можливий до завантаження екіпіровки.
    # 257 за межами списку завжди дає 0. Це не альтернативне позначення шару 1.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Пояснення параметрів і виконання:**

- 21 - шар Backpack; результат 0 можливий до завантаження екіпіровки.
- 257 за межами списку завжди дає 0. Це не альтернативне позначення шару 1.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
