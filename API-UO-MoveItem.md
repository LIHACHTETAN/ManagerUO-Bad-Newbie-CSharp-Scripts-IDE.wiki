# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.

## Точный синтаксис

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

## Параметры

- `id` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `item` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `amount` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove. По умолчанию 0.
- `targetContainer` — Serial контейнера или установленное имя AddObject; backpack/self/my выбирают рюкзак, receiving/catchbag — SetCatchBag, а без него рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимы, когда разрешаются в нужный контейнер. ground или 0 явно выбирает землю; -1 — прежний селектор рюкзака. Неизвестное или неустановленное имя вызывает ошибку до захвата предмета. Без аргумента назначения используется рюкзак.
- `container` — Serial контейнера или установленное имя AddObject; backpack/self/my выбирают рюкзак, receiving/catchbag — SetCatchBag, а без него рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимы, когда разрешаются в нужный контейнер. ground или 0 явно выбирает землю; -1 — прежний селектор рюкзака. Неизвестное или неустановленное имя вызывает ошибку до захвата предмета. Без аргумента назначения используется рюкзак.
- `x` — При контейнере — X в гампе, по умолчанию 65535 (автоматически). При земле — мировая X, по умолчанию X персонажа.
- `y` — Y в гампе либо мировая Y; по умолчанию 65535 для контейнера или Y персонажа для земли.
- `z` — Высота, по умолчанию 0 в контейнере либо Z персонажа на земле.
- `timeout` — Седьмой аргумент: максимум ожидания в мс, по умолчанию 1000; отрицательное значение приравнивается к 0. Используется только с восьмым waitConfirmation=true.
- `waitConfirmation` — Восьмой аргумент: true/1 включает ожидание наблюдаемого изменения мира; false/0 (по умолчанию) возвращает результат отправки запроса.

## Возвращает

Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При waitConfirmation=true единица дополнительно требует наблюдаемого изменения контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число перенесённых items. Сервер может отказать в действии.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Поддерживаются все длины от 1 до 8 аргументов. При заданном x можно опустить y/z: для них применяются описанные значения по умолчанию.
- Известное имя назначения разрешается до захвата. Для земли используйте явно ground/0; опечатка в имени не должна сбрасывать предмет на пол.
- Предмет может находиться в сундуке, сумке или рюкзаке: ground задаёт назначение на земле независимо от исходного контейнера. В первом аргументе указывается serial самого предмета, а не сундука и не type. Команда сама выполняет захват; предварительно брать предмет мышью не нужно.
- При включённом DropCheckCoord сброс на землю дальше двух клеток отклоняется. Сервер дополнительно проверяет доступность места. X/Y — клетки карты, а не пиксели гампа; Z — высота выбранной поверхности, в том числе отрицательная. Для контейнера X/Y по-прежнему означают место внутри его гампа.
- Ожидание подтверждения использует состояние мира клиента: для частичного стека — уменьшение количества, для целого — контейнер, для земли ещё X/Y/Z. Внутри контейнера точное место гампа этим ожиданием не подтверждается; исчезновение/слияние стека может осложнить проверку.
- Это не подтверждение отдельным transaction ID. Если предмет уже находился в том же контейнере, совпадение контейнера не доказывает новое перемещение внутри гампа.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. MoveItem

Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.

Зарегистрированные формы:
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

Поддерживаются все длины от 1 до 8 аргументов. При заданном x можно опустить y/z: для них применяются описанные значения по умолчанию.

Проверенный фрагмент C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveItem`.

#### 2. MoveItem

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Известное имя назначения разрешается до захвата. Для земли используйте явно ground/0; опечатка в имени не должна сбрасывать предмет на пол.

Проверенный фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveItem`.

#### 3. MoveItem

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Предмет может находиться в сундуке, сумке или рюкзаке: ground задаёт назначение на земле независимо от исходного контейнера. В первом аргументе указывается serial самого предмета, а не сундука и не type. Команда сама выполняет захват; предварительно брать предмет мышью не нужно.

Проверенный фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveItem`.

#### 4. MoveItem

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

При включённом DropCheckCoord сброс на землю дальше двух клеток отклоняется. Сервер дополнительно проверяет доступность места. X/Y — клетки карты, а не пиксели гампа; Z — высота выбранной поверхности, в том числе отрицательная. Для контейнера X/Y по-прежнему означают место внутри его гампа.

Проверенный фрагмент C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveItem`.

#### 5. Register

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Ожидание подтверждения использует состояние мира клиента: для частичного стека — уменьшение количества, для целого — контейнер, для земли ещё X/Y/Z. Внутри контейнера точное место гампа этим ожиданием не подтверждается; исчезновение/слияние стека может осложнить проверку.

Проверенный фрагмент C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

#### 6. Register

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Это не подтверждение отдельным transaction ID. Если предмет уже находился в том же контейнере, совпадение контейнера не доказывает новое перемещение внутри гампа.

Проверенный фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

#### 7. Register

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Это не подтверждение отдельным transaction ID. Если предмет уже находился в том же контейнере, совпадение контейнера не доказывает новое перемещение внутри гампа.

Проверенный фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

#### 8. Register

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Это не подтверждение отдельным transaction ID. Если предмет уже находился в том же контейнере, совпадение контейнера не доказывает новое перемещение внутри гампа.

Проверенный фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

#### 9. Register

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Это не подтверждение отдельным transaction ID. Если предмет уже находился в том же контейнере, совпадение контейнера не доказывает новое перемещение внутри гампа.

Проверенный фрагмент C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При waitConfirmation=true единица дополнительно требует наблюдаемого изменения контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число перенесённых items. Сервер может отказать в действии.


## Примеры

### Весь предмет в рюкзак

```vb
# Весь предмет в рюкзак
#
# Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
#
# Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При
# waitConfirmation=true единица дополнительно требует наблюдаемого изменения
# контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число
# перенесённых items. Сервер может отказать в действии.

SUB Main()
    # loot — имя AddObject; amount отсутствует и равен 0, назначение — рюкзак.
    # Переносится один предмет/стек, а не все предметы данного типа.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Разбор параметров и выполнения:**

- loot — имя AddObject; amount отсутствует и равен 0, назначение — рюкзак.
- Переносится один предмет/стек, а не все предметы данного типа.

### Часть стека в конкретное место сундука

```vb
# Часть стека в конкретное место сундука
#
# Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
#
# Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При
# waitConfirmation=true единица дополнительно требует наблюдаемого изменения
# контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число
# перенесённых items. Сервер может отказать в действии.

SUB Main()
    # amount=10 единиц одной стопки, chest — имя контейнера, x/y=60/70 внутри гампа, z=0.
    # Количество не имеет значения «десять стопок», принятого у MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Разбор параметров и выполнения:**

- amount=10 единиц одной стопки, chest — имя контейнера, x/y=60/70 внутри гампа, z=0.
- Количество не имеет значения «десять стопок», принятого у MassMove.

### Земля под персонажем

```vb
# Земля под персонажем
#
# Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
#
# Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При
# waitConfirmation=true единица дополнительно требует наблюдаемого изменения
# контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число
# перенесённых items. Сервер может отказать в действии.

SUB Main()
    # ground явно выбирает землю; отсутствующие X/Y/Z берутся у персонажа.
    # Для другой точки передайте её мировые координаты, учитывая дальность и DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Разбор параметров и выполнения:**

- ground явно выбирает землю; отсутствующие X/Y/Z берутся у персонажа.
- Для другой точки передайте её мировые координаты, учитывая дальность и DropCheckCoord.

### Из сундука на землю рядом с персонажем

```vb
# Из сундука на землю рядом с персонажем
#
# Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
#
# Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При
# waitConfirmation=true единица дополнительно требует наблюдаемого изменения
# контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число
# перенесённых items. Сервер может отказать в действии.

SUB Main()
    # ground_item — сохранённый serial выбранного предмета в открытом сундуке. Исходный сундук
    # отдельным параметром не передаётся. amount=0 берёт весь стек; например, 10 возьмёт до десяти
    # единиц этого стека.
    # ground явно выбирает землю. x/y — абсолютные координаты клетки на одну клетку по X от
    # персонажа; z берётся у персонажа и подходит, если соседняя поверхность на той же высоте. На
    # лестнице, столе или другом этаже задайте фактическую Z нужной поверхности.
    # sent=1 означает отправку запроса клиентом; без восьмого параметра подтверждение сервера не
    # ожидается. Значение 0 означает, что запрос выполнить не удалось. Это проверка 1/0, поэтому
    # допустимы sent = TRUE и sent = FALSE.
    # Для сброса непосредственно под ноги достаточно UO.MoveItem('ground_item', 0, 'ground'): все
    # три координаты будут взяты у персонажа. Для помещения внутрь сундука вместо ground укажите
    # serial/имя сундука и координаты его гампа.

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

**Разбор параметров и выполнения:**

- ground_item — сохранённый serial выбранного предмета в открытом сундуке. Исходный сундук отдельным параметром не передаётся. amount=0 берёт весь стек; например, 10 возьмёт до десяти единиц этого стека.
- ground явно выбирает землю. x/y — абсолютные координаты клетки на одну клетку по X от персонажа; z берётся у персонажа и подходит, если соседняя поверхность на той же высоте. На лестнице, столе или другом этаже задайте фактическую Z нужной поверхности.
- sent=1 означает отправку запроса клиентом; без восьмого параметра подтверждение сервера не ожидается. Значение 0 означает, что запрос выполнить не удалось. Это проверка 1/0, поэтому допустимы sent = TRUE и sent = FALSE.
- Для сброса непосредственно под ноги достаточно UO.MoveItem('ground_item', 0, 'ground'): все три координаты будут взяты у персонажа. Для помещения внутрь сундука вместо ground укажите serial/имя сундука и координаты его гампа.

### Запросить наблюдаемое подтверждение

```vb
# Запросить наблюдаемое подтверждение
#
# Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
#
# Integer 1 — клиент принял запрос захвата и сброса; 0 — запрос выполнить не удалось. При
# waitConfirmation=true единица дополнительно требует наблюдаемого изменения
# контейнера/координат или уменьшения исходного стека. Это не serial нового стека и не число
# перенесённых items. Сервер может отказать в действии.

SUB Main()
    # timeout=1500 мс используется, потому что waitConfirmation=TRUE. x/y=-1 — автоматическое место.
    # 0 может означать тайм-аут уже отправленного запроса. Не повторяйте перенос вслепую; сначала
    # проверьте текущее состояние предмета.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- timeout=1500 мс используется, потому что waitConfirmation=TRUE. x/y=-1 — автоматическое место.
- 0 может означать тайм-аут уже отправленного запроса. Не повторяйте перенос вслепую; сначала проверьте текущее состояние предмета.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
