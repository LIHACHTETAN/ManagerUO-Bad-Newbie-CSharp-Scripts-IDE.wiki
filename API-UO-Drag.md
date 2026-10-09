# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows.

## Точный синтаксис

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Параметры

- `id` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `amount` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove. При отсутствии равен 0.
- `timeout` — Необязательный третий аргумент: ожидание наблюдаемого Picking до указанного числа миллисекунд; по умолчанию 0. Отрицательное значение приравнивается к 0.
- `fromX` — Только форма из четырёх Integer: начальный X мыши в пикселях клиентского окна.
- `fromY` — Начальный Y мыши в пикселях клиентского окна.
- `toX` — Конечный X мыши в пикселях.
- `toY` — Конечный Y мыши в пикселях.

## Возвращает

При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах Unit: возвращаемого значения нет. Это не ID предмета.

## Поведение

- Для игрового переноса предпочтительна форма id[,amount[,timeout]] и последующий DropItem либо единый MoveItem.
- Форма fromX/fromY/toX/toY использует события мыши Windows: перемещение, нажатие, перемещение, отпускание. Она не имеет серверного подтверждения и зависит от реального содержимого/фокуса окна.
- Занятый курсор не равнозначен успешному переносу в назначение. Захват и сброс — отдельные действия.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. Drag

Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows. Для игрового переноса предпочтительна форма id[,amount[,timeout]] и последующий DropItem либо единый MoveItem. Форма fromX/fromY/toX/toY использует события мыши Windows: перемещение, нажатие, перемещение, отпускание. Она не имеет серверного подтверждения и зависит от реального содержимого/фокуса окна. Занятый курсор не равнозначен успешному переносу в назначение. Захват и сброс — отдельные действия.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Drag`.

#### 2. Drag

Метод `Drag` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Drag`.

#### 3. Drag

Метод `Drag` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `DragItem`, `Picking`, `Wait`.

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

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Drag`.

#### 4. Drag

Метод `Drag` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Drag`.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Drag`.

#### 5. DragItem

Метод `DragItem` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `DragItem`.

#### 6. Picking

Метод `Picking` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Picking`.

#### 7. Wait

Метод `Wait` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Wait`.

#### 8. Drag

Метод `Drag` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Drag`.

Итог внешней команды: При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах Unit: возвращаемого значения нет. Это не ID предмета.


## Примеры

### Поднять весь стек и положить в рюкзак

```vb
# Поднять весь стек и положить в рюкзак
#
# Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь
# в окне Windows.
#
# При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также
# наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах
# Unit: возвращаемого значения нет. Это не ID предмета.

SUB Main()
    # loot — serial через AddObject. amount=0 означает весь стек; -1/-1 задаёт автоматическое место
    # в гампе.
    # DropItem завершает захват того же runtime. Единица означает отправку запроса, а не
    # подтверждение сервера.

    # loot — serial через AddObject. amount=0 означает весь стек; -1/-1 задаёт автоматическое место в гампе.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- loot — serial через AddObject. amount=0 означает весь стек; -1/-1 задаёт автоматическое место в гампе.
- DropItem завершает захват того же runtime. Единица означает отправку запроса, а не подтверждение сервера.

### Взять часть стека с ограниченным ожиданием

```vb
# Взять часть стека с ограниченным ожиданием
#
# Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь
# в окне Windows.
#
# При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также
# наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах
# Unit: возвращаемого значения нет. Это не ID предмета.

SUB Main()
    # amount=10 — до десяти единиц одной стопки; timeout=500 мс.
    # 44/55 — координаты внутри рюкзака, не карты. Если предмет взять нельзя, DropItem не
    # вызывается.

    # amount=10 — до десяти единиц одной стопки; timeout=500 мс.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- amount=10 — до десяти единиц одной стопки; timeout=500 мс.
- 44/55 — координаты внутри рюкзака, не карты. Если предмет взять нельзя, DropItem не вызывается.

### Проверить занятые руки до захвата

```vb
# Проверить занятые руки до захвата
#
# Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь
# в окне Windows.
#
# При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также
# наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах
# Unit: возвращаемого значения нет. Это не ID предмета.

SUB Main()
    # Один аргумент Drag означает весь стек и timeout=0.
    # Picking проверяет общий курсор клиента. Не запускайте два независимых переноса одновременно.

    # Один аргумент Drag означает весь стек и timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Один аргумент Drag означает весь стек и timeout=0.
- Picking проверяет общий курсор клиента. Не запускайте два независимых переноса одновременно.

### Четыре координаты мыши

```vb
# Четыре координаты мыши
#
# Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь
# в окне Windows.
#
# При 1..3 аргументах Integer: 1 — запрос подъёма принят клиентом (при timeout>0 также
# наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах
# Unit: возвращаемого значения нет. Это не ID предмета.

SUB Main()
    # Это пиксели окна: начало (100,120), конец (260,180). Здесь нет serial, amount или timeout.
    # Используйте только когда нужные элементы находятся в этих местах; для предметов надёжнее
    # адресация по serial.

    # Это пиксели окна: начало (100,120), конец (260,180). Здесь нет serial, amount или timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Разбор параметров и выполнения:**

- Это пиксели окна: начало (100,120), конец (260,180). Здесь нет serial, amount или timeout.
- Используйте только когда нужные элементы находятся в этих местах; для предметов надёжнее адресация по serial.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
