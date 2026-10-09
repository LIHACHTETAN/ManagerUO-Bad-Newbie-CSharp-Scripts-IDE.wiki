# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.

## Точный синтаксис

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Параметры

- `MoveIntoID` — Serial назначения, backpack либо установленное имя AddObject. Число 0 означает землю. Используйте backpack, а не self: этот низкоуровневый аргумент разрешает self в serial персонажа.
- `X` — Для контейнера — место внутри гампа (-1/65535 автоматически); для земли — мировая X.
- `Y` — Для контейнера — место внутри гампа (-1/65535 автоматически); для земли — мировая Y.
- `Z` — Высота сброса; в контейнере обычно 0, на земле фактическая Z точки.

## Возвращает

Integer 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор изменился/недоступен или назначение недопустимо. Метадата Any совместимости не меняет этот результат. Это не количество и не serial.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Требуются все четыре аргумента. Этот вариант не берёт предмет заново; Drop и MoveItem выполняют полный перенос по serial.
- Проверяется, что удерживается именно предмет, запомненный этим runtime. Чужой либо вручную взятый предмет не должен сбрасываться случайно.
- После отправки память захвата очищается. Установленный GrabDelay добавляет паузу в потоке скрипта. Серверный отказ возможен после возврата.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime. В этой стадии вызываются `DropDraggedItem`. Требуются все четыре аргумента. Этот вариант не берёт предмет заново; Drop и MoveItem выполняют полный перенос по serial. Проверяется, что удерживается именно предмет, запомненный этим runtime. Чужой либо вручную взятый предмет не должен сбрасываться случайно. После отправки память захвата очищается. Установленный GrabDelay добавляет паузу в потоке скрипта. Серверный отказ возможен после возврата.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

Метод `DropDraggedItem` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`. Читается или изменяется состояние `GrabDelay`.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `DropDraggedItem`.

Итог внешней команды: Integer 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор изменился/недоступен или назначение недопустимо. Метадата Any совместимости не меняет этот результат. Это не количество и не serial.


## Примеры

### Автоматическое место в рюкзаке

```vb
# Автоматическое место в рюкзаке
#
# Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.
#
# Integer 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор
# изменился/недоступен или назначение недопустимо. Метадата Any совместимости не меняет этот
# результат. Это не количество и не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # Проверяется успешный захват до сброса.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Проверяется успешный захват до сброса.

### Место внутри сундука

```vb
# Место внутри сундука
#
# Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.
#
# Integer 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор
# изменился/недоступен или назначение недопустимо. Метадата Any совместимости не меняет этот
# результат. Это не количество и не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # chest задан через AddObject. X=60/Y=70 — координаты в его гампе.
    # amount=10 относится к Drag, у DropItem собственного количества нет.

    # chest задан через AddObject. X=60/Y=70 — координаты в его гампе.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- chest задан через AddObject. X=60/Y=70 — координаты в его гампе.
- amount=10 относится к Drag, у DropItem собственного количества нет.

### Положить на землю под персонажем

```vb
# Положить на землю под персонажем
#
# Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.
#
# Integer 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор
# изменился/недоступен или назначение недопустимо. Метадата Any совместимости не меняет этот
# результат. Это не количество и не serial.
#
# Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF
# result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE
# THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и
# сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся
# состояние.

SUB Main()
    # MoveIntoID=0 явно выбирает землю.
    # X/Y/Z — точка мира, а не координаты контейнера.

    # MoveIntoID=0 явно выбирает землю.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- MoveIntoID=0 явно выбирает землю.
- X/Y/Z — точка мира, а не координаты контейнера.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
