# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.

## Точний синтаксис

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `item` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це не число стопок, що обмежує MassMove. Типово 0.
- `targetContainer` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground чи 0 явно вибирає землю; -1 – колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `container` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground чи 0 явно вибирає землю; -1 – колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `x` — При контейнері – X у гампі, за замовчуванням 65535 (автоматично). При землі світова X, за умовчанням X персонажа.
- `y` — Y у гампі чи світова Y; за замовчуванням 65535 для контейнера або персонажа Y для землі.
- `z` — Висота, за умовчанням 0 у контейнері чи Z персонажа землі.
- `timeout` — Сьомий аргумент: максимум очікування в мс за замовчуванням 1000; негативне значення дорівнює 0. Використовується лише з восьмим waitConfirmation=true.
- `waitConfirmation` — Восьмий аргумент: true/1 включає очікування зміни світу, що спостерігається; false/0 (за промовчанням) повертає результат відправки запиту.

## Повертає

Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При waitConfirmation=true одиниця додатково вимагає зміни контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число перенесених items. Сервер може відмовити у дії.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Підтримуються всі довжини від 1 до аргументів 8. При заданому x можна опустити y/z: для них застосовуються описані значення за промовчанням.
- Відоме ім'я призначення дозволяється до захоплення. Для землі використовуйте явно ground/0; друкарська помилка в імені не повинна скидати предмет на підлогу.
- Предмет може бути в скрині, сумці або рюкзаку: ground задає призначення на землі незалежно від вихідного контейнера. У першому аргументі вказується serial самого предмета, а не скрині та не type. Команда сама виконує захоплення; Попередньо брати предмет мишею не потрібно.
- При включеному DropCheckCoord скидання на землю далі двох клітин відхиляється. Сервер додатково перевіряє доступність місця. X/Y - клітини карти, а не пікселі гампа; Z – висота вибраної поверхні, у тому числі негативна. Для контейнера X/Y, як і раніше, означають місце всередині його гампа.
- Очікування підтвердження використовує стан світу клієнта: для часткового стека – зменшення кількості, для цілого – контейнер, для землі ще X/Y/Z. Всередині контейнера точне місце гампа цим очікуванням не підтверджується; зникнення/злиття стека може ускладнити перевірку.
- Це не є підтвердженням окремим transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. MoveItem

Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.

Зареєстровані форми:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

Підтримуються всі довжини від 1 до аргументів 8. При заданому x можна опустити y/z: для них застосовуються описані значення за промовчанням.

Перевірений фрагмент C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `MoveItem`.

#### 2. MoveItem

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Відоме ім'я призначення дозволяється до захоплення. Для землі використовуйте явно ground/0; друкарська помилка в імені не повинна скидати предмет на підлогу.

Перевірений фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `MoveItem`.

#### 3. MoveItem

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Предмет може бути в скрині, сумці або рюкзаку: ground задає призначення на землі незалежно від вихідного контейнера. У першому аргументі вказується serial самого предмета, а не скрині та не type. Команда сама виконує захоплення; Попередньо брати предмет мишею не потрібно.

Перевірений фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `MoveItem`.

#### 4. MoveItem

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

При включеному DropCheckCoord скидання на землю далі двох клітин відхиляється. Сервер додатково перевіряє доступність місця. X/Y - клітини карти, а не пікселі гампа; Z – висота вибраної поверхні, у тому числі негативна. Для контейнера X/Y, як і раніше, означають місце всередині його гампа.

Перевірений фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `MoveItem`.

#### 5. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Очікування підтвердження використовує стан світу клієнта: для часткового стека – зменшення кількості, для цілого – контейнер, для землі ще X/Y/Z. Всередині контейнера точне місце гампа цим очікуванням не підтверджується; зникнення/злиття стека може ускладнити перевірку.

Перевірений фрагмент C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 6. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Це не є підтвердженням окремим transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

Перевірений фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 7. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Це не є підтвердженням окремим transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

Перевірений фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 8. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Це не є підтвердженням окремим transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

Перевірений фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 9. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Це не є підтвердженням окремим transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

Перевірений фрагмент C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При waitConfirmation=true одиниця додатково вимагає зміни контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число перенесених items. Сервер може відмовити у дії.


## Приклади

### Весь предмет у рюкзаку

```vb
# Весь предмет у рюкзаку
#
# Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.
#
# Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При
# waitConfirmation=true одиниця додатково вимагає зміни, що спостерігається
# контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число
# перенесених items. Сервер може відмовити у дії.

SUB Main()
    # loot - ім'я AddObject; amount відсутній і дорівнює 0, призначення рюкзак.
    # Переноситься один предмет/стек, а чи не всі предмети цього типу.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Пояснення параметрів і виконання:**

- loot - ім'я AddObject; amount відсутній і дорівнює 0, призначення рюкзак.
- Переноситься один предмет/стек, а чи не всі предмети цього типу.

### Частина стека в конкретне місце скрині

```vb
# Частина стека в конкретне місце скрині
#
# Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.
#
# Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При
# waitConfirmation=true одиниця додатково вимагає зміни, що спостерігається
# контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число
# перенесених items. Сервер може відмовити у дії.

SUB Main()
    # amount=10 одиниць однієї стоси, chest — ім'я контейнера, x/y=60/70 всередині гампа, z=0.
    # Кількість немає значення «десять стопок», прийнятого у MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Пояснення параметрів і виконання:**

- amount=10 одиниць однієї стоси, chest — ім'я контейнера, x/y=60/70 всередині гампа, z=0.
- Кількість немає значення «десять стопок», прийнятого у MassMove.

### Земля під персонажем

```vb
# Земля під персонажем
#
# Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.
#
# Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При
# waitConfirmation=true одиниця додатково вимагає зміни, що спостерігається
# контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число
# перенесених items. Сервер може відмовити у дії.

SUB Main()
    # ground явно вибирає землю; відсутні X/Y/Z беруться у персонажа.
    # Для іншої точки передайте її світові координати з огляду на дальність і DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Пояснення параметрів і виконання:**

- ground явно вибирає землю; відсутні X/Y/Z беруться у персонажа.
- Для іншої точки передайте її світові координати з огляду на дальність і DropCheckCoord.

### Із скрині на землю поруч із персонажем

```vb
# Із скрині на землю поруч із персонажем
#
# Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.
#
# Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При
# waitConfirmation=true одиниця додатково вимагає зміни, що спостерігається
# контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число
# перенесених items. Сервер може відмовити у дії.

SUB Main()
    # ground_item — збережений serial обраного предмета у відкритому скрині. Вихідна скриня
    # окремим параметром не передається. amount=0 бере весь стек; наприклад, 10 візьме до десяти
    # одиниць цього стеку.
    # ground явно вибирає землю. x/y - абсолютні координати клітини на одну клітинку по X від
    # персонажа; z береться у персонажа і підходить, якщо сусідня поверхня на тій самій висоті. на
    # сходах, столі або іншому поверсі задайте фактичну Z потрібної поверхні.
    # sent=1 означає надсилання запиту клієнтом; без восьмого параметра підтвердження сервера не
    # очікується. Значення 0 означає, що виконати запит не вдалося. Це перевірка 1/0, тому
    # допустимі sent = TRUE та sent = FALSE.
    # Для скидання безпосередньо під ноги достатньо UO.MoveItem('ground_item', 0, 'ground'): все
    # три координати буде взято у персонажа. Для приміщення всередину скрині замість ground вкажіть
    # serial/ім'я скрині та координати її гампа.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ground_item — збережений serial обраного предмета у відкритому скрині. Вихідна скриня окремим параметром не передається. amount=0 бере весь стек; наприклад, 10 візьме до десяти одиниць цього стека.
- ground явно вибирає землю. x/y - абсолютні координати клітини на одну клітинку по X від персонажа; z береться у персонажа і підходить, якщо сусідня поверхня на тій самій висоті. На сходах, столі або на іншому поверсі задайте фактичну Z потрібної поверхні.
- sent=1 означає надсилання запиту клієнтом; без восьмого параметра підтвердження сервера не очікується. Значення 0 означає, що виконати запит не вдалося. Це перевірка 1/0, тому допустимі sent = TRUE та sent = FALSE.
- Для скидання безпосередньо під ноги достатньо UO.MoveItem('ground_item', 0, 'ground'): всі три координати будуть взяті у персонажа. Для розміщення всередину скрині замість ground вкажіть serial/ім'я скрині та координати її гампа.

### Запросити підтвердження, що спостерігається

```vb
# Запросити підтвердження, що спостерігається
#
# Переносить один конкретний предмет/стек serial: захоплення і скидання в контейнер або на землю.
#
# Integer 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При
# waitConfirmation=true одиниця додатково вимагає зміни, що спостерігається
# контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число
# перенесених items. Сервер може відмовити у дії.

SUB Main()
    # timeout=1500 мс використовується, тому що waitConfirmation=TRUE. x/y=-1 – автоматичне місце.
    # 0 може означати тайм-аут вже надісланого запиту. Не повторюйте перенесення наосліп; спочатку
    # перевірте стан предмета.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- timeout=1500 мс використовується, тому що waitConfirmation=TRUE. x/y=-1 – автоматичне місце.
- 0 може означати тайм-аут вже надісланого запиту. Не повторюйте перенесення наосліп; Перевірте поточний стан предмета.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
