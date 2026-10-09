# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Піднімає конкретний предмет та запам'ятовує його для DropItem цього runtime.

## Точний синтаксис

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Параметри

- `ObjID` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `Count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це не число стопок, що обмежує MassMove.

## Повертає

Integer 1 - клієнт прийняв підйом; 0 – предмет не знайдено або PickUp відмовив. Метадат сумісності Any не означає довільний тип результату. Це не serial.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Обидва аргументи є обов'язковими. Вбудованого очікування доказу немає; форма Drag(id,amount,timeout) додає очікування локального Picking.
- Після успішного захоплення завершіть дію DropItem. Предмет, вручну взятий мишею, не встановлює пам'ять DragItem цього runtime.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Піднімає конкретний предмет та запам'ятовує його для DropItem цього runtime. У цій стадії викликаються `DragItem`. Обидва аргументи є обов'язковими. Вбудованого очікування доказу немає; форма Drag(id,amount,timeout) додає очікування локального Picking. Після успішного захоплення завершіть дію DropItem. Предмет, вручну взятий мишею, не встановлює пам'ять DragItem цього runtime.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. DragItem

Метод `DragItem` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DragItem`.

Підсумок зовнішньої команди: Integer 1 - клієнт прийняв підйом; 0 – предмет не знайдено або PickUp відмовив. Метадат сумісності Any не означає довільний тип результату. Це не serial.


## Приклади

### Підняти весь стек

```vb
# Підняти весь стек
#
# Піднімає конкретний предмет та запам'ятовує його для DropItem цього runtime.
#
# Integer 1 - клієнт прийняв підйом; 0 – предмет не знайдено або PickUp відмовив. Метадат
# сумісності Any не означає довільний тип результату. Це не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # ObjID=loot через AddObject, Count=0 - весь стек.
    # Друга команда скидає той самий піднятий предмет.

    # ObjID=loot через AddObject, Count=0 - весь стек.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID=loot через AddObject, Count=0 - весь стек.
- Друга команда скидає той самий піднятий предмет.

### Підняти п'ять одиниць

```vb
# Підняти п'ять одиниць
#
# Піднімає конкретний предмет та запам'ятовує його для DropItem цього runtime.
#
# Integer 1 - клієнт прийняв підйом; 0 – предмет не знайдено або PickUp відмовив. Метадат
# сумісності Any не означає довільний тип результату. Це не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # Замініть ObjID своїм serial. Count=5 відноситься до одиниць одного стопки.
    # Місце 44/55 знаходиться всередині рюкзакового гампа.

    # Замініть ObjID своїм serial. Count=5 відноситься до одиниць одного стопки.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Замініть ObjID своїм serial. Count=5 відноситься до одиниць одного стопки.
- Місце 44/55 знаходиться всередині рюкзакового гампа.

### Показати невдале захоплення

```vb
# Показати невдале захоплення
#
# Піднімає конкретний предмет та запам'ятовує його для DropItem цього runtime.
#
# Integer 1 - клієнт прийняв підйом; 0 – предмет не знайдено або PickUp відмовив. Метадат
# сумісності Any не означає довільний тип результату. Це не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # picked — Integer 1/0.
    # Не спричиняйте DropItem після невдалого захоплення: курсор може належати іншій дії.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- picked — Integer 1/0.
- Не спричиняйте DropItem після невдалого захоплення: курсор може належати іншій дії.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
