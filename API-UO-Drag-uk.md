# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows.

## Точний синтаксис

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це не число стопок, що обмежує MassMove. За відсутності дорівнює 0.
- `timeout` — Необов'язковий третій аргумент: очікування Picking, що спостерігається, до вказаного числа мілісекунд; за замовчуванням 0. Негативне значення дорівнює 0.
- `fromX` — Лише форма із чотирьох Integer: початковий X миші в пікселях клієнтського вікна.
- `fromY` — Початковий Y миші у пікселях клієнтського вікна.
- `toX` — Кінцевий X миші у пікселях.
- `toY` — Кінцевий Y миші у пікселях.

## Повертає

При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох аргументах Unit: значення, що повертається, немає. Це не предмет ID.

## Поведінка

- Для ігрового перенесення переважна форма id [, amount [, timeout]] і наступний DropItem або єдиний MoveItem.
- Форма fromX/fromY/toX/toY використовує події миші Windows: переміщення, натискання, переміщення, відпускання. Вона не має підтвердження сервера і залежить від реального вмісту/фокусу вікна.
- Зайнятий курсор не рівнозначний успішному перенесенню призначення. Захоплення та скидання - окремі дії.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. Drag

Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows. Для ігрового перенесення переважна форма id [, amount [, timeout]] і наступний DropItem або єдиний MoveItem. Форма fromX/fromY/toX/toY використовує події миші Windows: переміщення, натискання, переміщення, відпускання. Вона не має підтвердження сервера і залежить від реального вмісту/фокусу вікна. Зайнятий курсор не рівнозначний успішному перенесенню призначення. Захоплення та скидання - окремі дії.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Drag`.

#### 2. Drag

Метод `Drag` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Drag`.

#### 3. Drag

Метод `Drag` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `DragItem`, `Picking`, `Wait`.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Drag`.

#### 4. Drag

Метод `Drag` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Drag`.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Drag`.

#### 5. DragItem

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

#### 6. Picking

Метод `Picking` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Picking`.

#### 7. Wait

Метод `Wait` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Wait`.

#### 8. Drag

Метод `Drag` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Drag`.

Підсумок зовнішньої команди: При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох аргументах Unit: значення, що повертається, немає. Це не предмет ID.


## Приклади

### Підняти весь стек і покласти в рюкзак

```vb
# Підняти весь стек і покласти в рюкзак
#
# Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні
# Windows.
#
# При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також
# спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох
# аргументах Unit: значення, що повертається, немає. Це не предмет ID.

SUB Main()
    # loot - serial через AddObject. amount=0 означає весь стек; -1/-1 задає автоматичне місце у
    # гампі.
    # DropItem завершує захоплення того самого runtime. Одиниця означає надсилання запиту, а не
    # підтвердження сервера.

    # loot - serial через AddObject. amount=0 означає весь стек; -1/-1 задає автоматичне місце у гампі.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- loot - serial через AddObject. amount=0 означає весь стек; -1/-1 задає автоматичне місце у гампі.
- DropItem завершує захоплення того самого runtime. Одиниця означає надсилання запиту, а не підтвердження сервера.

### Взяти частину стека з обмеженим очікуванням

```vb
# Взяти частину стека з обмеженим очікуванням
#
# Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні
# Windows.
#
# При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також
# спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох
# аргументах Unit: значення, що повертається, немає. Це не предмет ID.

SUB Main()
    # amount=10 - до десяти одиниць одного стопки; timeout=500 мс.
    # 44/55 - координати всередині рюкзака, не карти. Якщо предмет не можна взяти, DropItem не
    # викликається.

    # amount=10 - до десяти одиниць одного стопки; timeout=500 мс.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- amount=10 - до десяти одиниць одного стопки; timeout=500 мс.
- 44/55 - координати всередині рюкзака, не карти. Якщо предмет не можна взяти, DropItem не викликається.

### Перевірити зайняті руки до захоплення

```vb
# Перевірити зайняті руки до захоплення
#
# Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні
# Windows.
#
# При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також
# спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох
# аргументах Unit: значення, що повертається, немає. Це не предмет ID.

SUB Main()
    # Один аргумент Drag означає весь стек та timeout=0.
    # Picking перевіряє загальний курсор клієнта. Не запускайте два незалежні перенесення одночасно.

    # Один аргумент Drag означає весь стек та timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Один аргумент Drag означає весь стек та timeout=0.
- Picking перевіряє загальний курсор клієнта. Не запускайте два незалежні перенесення одночасно.

### Чотири координати миші

```vb
# Чотири координати миші
#
# Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні
# Windows.
#
# При 1..3 аргументи Integer: 1 — запит підйому прийнятий клієнтом (при timeout>0 також
# спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох
# аргументах Unit: значення, що повертається, немає. Це не предмет ID.

SUB Main()
    # Це пікселі вікна: початок (100, 120), кінець (260, 180). Тут немає serial, amount або timeout.
    # Використовуйте лише коли потрібні елементи знаходяться у цих місцях; для предметів надійніше
    # адресація serial.

    # Це пікселі вікна: початок (100, 120), кінець (260, 180). Тут немає serial, amount або timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Пояснення параметрів і виконання:**

- Це пікселі вікна: початок (100, 120), кінець (260, 180). Тут немає serial, amount або timeout.
- Використовуйте лише коли потрібні елементи знаходяться у цих місцях; для предметів надійніше адресація serial.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
