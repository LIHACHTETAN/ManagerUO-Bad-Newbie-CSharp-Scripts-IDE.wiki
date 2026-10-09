# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скидає предмет, раніше успішно взятий Drag/DragItem у тому самому runtime.

## Точний синтаксис

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Параметри

- `MoveIntoID` — Serial призначення, backpack або встановлене ім'я AddObject. Число 0 означає землю. Використовуйте backpack, а не self: цей низькорівневий аргумент дозволяє self в персонажі serial.
- `X` — Для контейнера місце всередині гампа (-1/65535 автоматично); для землі - світова X.
- `Y` — Для контейнера місце всередині гампа (-1/65535 автоматично); для землі - світова Y.
- `Z` — Висота скидання; у контейнері зазвичай 0, на землі фактична Z точки.

## Повертає

Integer 1 - скидання відправлено і курсор відзначений Dropped; 0 - не було успішного DragItem, курсор змінився/недоступний або призначення неприпустиме. Метадата сумісності Any не змінює цей результат. Це не кількість та не serial.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Потрібні всі чотири аргументи. Цей варіант не бере предмет наново; Drop і MoveItem виконують повне перенесення serial.
- Перевіряється, що утримується саме предмет, який запам'ятав цим runtime. Чужий чи вручну взятий предмет нічого не винні скидатися випадково.
- Після надсилання пам'ять захоплення очищається. Встановлений GrabDelay додає паузу у потоці скрипту. Серверна відмова можлива після повернення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Скидає предмет, раніше успішно взятий Drag/DragItem у тому самому runtime. У цій стадії викликаються `DropDraggedItem`. Потрібні всі чотири аргументи. Цей варіант не бере предмет наново; Drop і MoveItem виконують повне перенесення serial. Перевіряється, що утримується саме предмет, який запам'ятав цим runtime. Чужий чи вручну взятий предмет нічого не винні скидатися випадково. Після надсилання пам'ять захоплення очищається. Встановлений GrabDelay додає паузу у потоці скрипту. Серверна відмова можлива після повернення.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

Метод `DropDraggedItem` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`. Читається чи змінюється стан `GrabDelay`.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DropDraggedItem`.

Підсумок зовнішньої команди: Integer 1 - скидання відправлено і курсор відзначений Dropped; 0 - не було успішного DragItem, курсор змінився/недоступний або призначення неприпустиме. Метадата сумісності Any не змінює цей результат. Це не кількість та не serial.


## Приклади

### Автоматичне місце в рюкзаку

```vb
# Автоматичне місце в рюкзаку
#
# Скидає предмет, раніше успішно взятий Drag/DragItem у тому самому runtime.
#
# Integer 1 - скидання відправлено і курсор відзначений Dropped; 0 - не було успішного DragItem,
# курсор змінився/недоступний або призначення неприпустиме. Метадата сумісності Any не змінює
# цей результат. Це не кількість та не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # Перевіряється успішне захоплення до скидання.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Перевіряється успішне захоплення до скидання.

### Місце всередині скрині

```vb
# Місце всередині скрині
#
# Скидає предмет, раніше успішно взятий Drag/DragItem у тому самому runtime.
#
# Integer 1 - скидання відправлено і курсор відзначений Dropped; 0 - не було успішного DragItem,
# курсор змінився/недоступний або призначення неприпустиме. Метадата сумісності Any не змінює
# цей результат. Це не кількість та не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # chest встановлено через AddObject. X = 60 / Y = 70 - координати в його гампі.
    # amount=10 відноситься до Drag, у DropItem власної кількості немає.

    # chest встановлено через AddObject. X = 60 / Y = 70 - координати в його гампі.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- chest встановлено через AddObject. X = 60 / Y = 70 - координати в його гампі.
- amount=10 відноситься до Drag, у DropItem власної кількості немає.

### Покласти на землю під персонажем

```vb
# Покласти на землю під персонажем
#
# Скидає предмет, раніше успішно взятий Drag/DragItem у тому самому runtime.
#
# Integer 1 - скидання відправлено і курсор відзначений Dropped; 0 - не було успішного DragItem,
# курсор змінився/недоступний або призначення неприпустиме. Метадата сумісності Any не змінює
# цей результат. Це не кількість та не serial.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # MoveIntoID=0 явно вибирає землю.
    # X/Y/Z – точка світу, а не координати контейнера.

    # MoveIntoID=0 явно вибирає землю.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- MoveIntoID=0 явно вибирає землю.
- X/Y/Z – точка світу, а не координати контейнера.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
