# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Поднимает конкретный предмет и запоминает его для DropItem этого runtime.

## Точный синтаксис

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Параметры

- `ObjID` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `Count` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove.

## Возвращает

Integer 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата совместимости Any не означает произвольный тип результата. Это не serial.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Оба аргумента обязательны. Встроенного ожидания подтверждения нет; форма Drag(id,amount,timeout) добавляет ожидание локального Picking.
- После успешного захвата завершите действие DropItem. Предмет, вручную взятый мышью, не устанавливает память DragItem данного runtime.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Поднимает конкретный предмет и запоминает его для DropItem этого runtime. В этой стадии вызываются `DragItem`. Оба аргумента обязательны. Встроенного ожидания подтверждения нет; форма Drag(id,amount,timeout) добавляет ожидание локального Picking. После успешного захвата завершите действие DropItem. Предмет, вручную взятый мышью, не устанавливает память DragItem данного runtime.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. DragItem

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

Итог внешней команды: Integer 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата совместимости Any не означает произвольный тип результата. Это не serial.


## Примеры

### Поднять весь стек

```vb
# Поднять весь стек
#
# Поднимает конкретный предмет и запоминает его для DropItem этого runtime.
#
# Integer 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата
# совместимости Any не означает произвольный тип результата. Это не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # ObjID=loot через AddObject, Count=0 — весь стек.
    # Вторая команда сбрасывает тот же поднятый предмет.

    # ObjID=loot через AddObject, Count=0 — весь стек.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- ObjID=loot через AddObject, Count=0 — весь стек.
- Вторая команда сбрасывает тот же поднятый предмет.

### Поднять пять единиц

```vb
# Поднять пять единиц
#
# Поднимает конкретный предмет и запоминает его для DropItem этого runtime.
#
# Integer 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата
# совместимости Any не означает произвольный тип результата. Это не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # Замените ObjID своим serial. Count=5 относится к единицам одной стопки.
    # Место 44/55 находится внутри гампа рюкзака.

    # Замените ObjID своим serial. Count=5 относится к единицам одной стопки.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Замените ObjID своим serial. Count=5 относится к единицам одной стопки.
- Место 44/55 находится внутри гампа рюкзака.

### Показать неудачный захват

```vb
# Показать неудачный захват
#
# Поднимает конкретный предмет и запоминает его для DropItem этого runtime.
#
# Integer 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата
# совместимости Any не означает произвольный тип результата. Это не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # picked — Integer 1/0.
    # Не вызывайте DropItem после неудачного захвата: курсор может принадлежать другому действию.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- picked — Integer 1/0.
- Не вызывайте DropItem после неудачного захвата: курсор может принадлежать другому действию.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
