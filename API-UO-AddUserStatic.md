# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся. Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в pathfinder.

## Точный синтаксис

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Параметры

- `StaticItem` — числовой graphic либо legacy-текстовое значение.
- `WorldNum` — индекс карты для записи или локального статика.
- `graphic` — ID статика от `0` до `65535`.
- `z` — высота. При добавлении в pathfinder значение ограничивается диапазоном signed byte.
- `hue` — hue; при добавлении ограничивается диапазоном от `0` до `65535`.
- `map` — индекс карты; для обработки менеджером диапазон ограничен `0`–`255`.
- `x` — Мировая X пользовательского статика; Integer. Менеджер принимает координаты внутри текущей загруженной карты.
- `y` — Мировая Y пользовательского статика; Integer. Менеджер принимает координаты внутри текущей загруженной карты.

## Возвращает

Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`, `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или применён на сервере.

## Поведение

- - `UO.AddUserStatic('tree', 0)` — поскольку `tree` не является числом, сохраняет пару исходных значений как legacy-запись в состоянии runtime; pathfinder её не использует.
- Двухпараметрический вызов с числовым graphic добавляет статик этого graphic на текущие координаты персонажа, с `z` персонажа и hue `0`.
- Шестипараметрический вызов добавляет статик с заданными graphic, координатами, высотой, hue и картой. Pathfinding учитывает его только на активной карте и в соответствии с флагами graphic в клиентских tiledata.

Эти записи локальны для клиента скриптов: они не создают игровой объект, не отправляют сетевой запрос и не изменяют данные shard’а.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся. Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в pathfinder. В этой стадии вызываются `GetX`, `GetY`, `GetZ`. Читается или изменяется состояние `NextUserStaticId`, `UserStatics`. Ветви ошибки выбрасывают NativeSubrutineException: условия приведены в коде. - `UO.AddUserStatic('tree', 0)` — поскольку `tree` не является числом, сохраняет пару исходных значений как legacy-запись в состоянии runtime; pathfinder её не использует.
- Двухпараметрический вызов с числовым graphic добавляет статик этого graphic на текущие координаты персонажа, с `z` персонажа и hue `0`.
- Шестипараметрический вызов добавляет статик с заданными graphic, координатами, высотой, hue и картой. Pathfinding учитывает его только на активной карте и в соответствии с флагами graphic в клиентских tiledata.

Эти записи локальны для клиента скриптов: они не создают игровой объект, не отправляют сетевой запрос и не изменяют данные shard’а.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. Register

Метод `Register` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Register`.

#### 3. AddUserStatic

Метод `AddUserStatic` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `AddUserStatic`. Читается или изменяется состояние `NextUserStaticId`, `UserStatics`.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddUserStatic`.

#### 4. AddUserStatic

Метод `AddUserStatic` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `AddUserStatic`.

#### 5. GetX

Метод `GetX` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetX`.

#### 6. GetY

Метод `GetY` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetY`.

#### 7. GetZ

Метод `GetZ` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetZ`.

#### 8. AddUserStatic

Метод `AddUserStatic` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `AddUserStatic`.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `AddUserStatic`.

Итог внешней команды: Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`, `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или применён на сервере.


## Примеры

### Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.

```vb
# Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.
#
# Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic
# используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся.
# Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в
# pathfinder.
#
# Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`,
# `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в
# `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления
# legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или
# применён на сервере.

SUB Main()
    # Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.

    # Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Разбор параметров и выполнения:**

- Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.

### Числовой graphic добавляется в позицию персонажа на текущей карте.

```vb
# Числовой graphic добавляется в позицию персонажа на текущей карте.
#
# Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic
# используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся.
# Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в
# pathfinder.
#
# Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`,
# `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в
# `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления
# legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или
# применён на сервере.

SUB Main()
    # Числовой graphic добавляется в позицию персонажа на текущей карте.

    # Числовой graphic добавляется в позицию персонажа на текущей карте.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Разбор параметров и выполнения:**

- Числовой graphic добавляется в позицию персонажа на текущей карте.

### Явно добавить локальный static graphic в указанную позицию и на указанную карту.

```vb
# Явно добавить локальный static graphic в указанную позицию и на указанную карту.
#
# Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic
# используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся.
# Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в
# pathfinder.
#
# Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`,
# `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в
# `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления
# legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или
# применён на сервере.

SUB Main()
    # Явно добавить локальный static graphic в указанную позицию и на указанную карту.

    # Явно добавить локальный static graphic в указанную позицию и на указанную карту.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Разбор параметров и выполнения:**

- Явно добавить локальный static graphic в указанную позицию и на указанную карту.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
