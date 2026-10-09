# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска пути.

## Точный синтаксис

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Параметры

- `id` — Один аргумент: serial или алиас загруженного объекта, расстояние до которого нужно получить.
- `ObjID` — Один аргумент: serial или алиас загруженного объекта, расстояние до которого нужно получить.
- `x` — Два аргумента: мировая точка назначения. Началом служат GetX(self), GetY(self).
- `y` — Два аргумента: мировая точка назначения. Началом служат GetX(self), GetY(self).
- `id1` — В форме с тремя аргументами — serial/алиас объекта, координаты которого служат началом.
- `x1` — В форме с четырьмя аргументами — координаты начала. Никакой объект для этой формы не нужен.
- `y1` — В форме с четырьмя аргументами — координаты начала. Никакой объект для этой формы не нужен.
- `x2` — В формах с тремя/четырьмя аргументами — координаты конца. Не путайте их с serial второго объекта.
- `y2` — В формах с тремя/четырьмя аргументами — координаты конца. Не путайте их с serial второго объекта.

## Возвращает

Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль и диагональ на соседнюю клетку имеют расстояние 1. Высота Z и препятствия не учитываются. Для неизвестного serial форма с одним аргументом возвращает 0; для существующего объекта при отсутствии персонажа — 65535. Для неизвестного id1 форма с тремя аргументами использует (0,0), поэтому сначала проверяйте Exists(id1).

## Поведение

- Форма с одним объектом использует текущий центр расчёта дальности World.RangeSize и последнюю позицию из очереди шагов движущегося моба. Во время движения результат может отличаться от расчёта через GetX/GetY.
- Координатные формы работают с переданными числами. Для игровых координат используйте диапазон 0..65535; экстремальные значения Integer и переполнение разности не являются поддерживаемыми координатами.
- Команда не обещает достижимость цели. Для движения нужен MoveXY/NewMoveXY и проверка его результата; стены могут сделать реальный путь длиннее.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetDistance

Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска пути. Форма с одним объектом использует текущий центр расчёта дальности World.RangeSize и последнюю позицию из очереди шагов движущегося моба. Во время движения результат может отличаться от расчёта через GetX/GetY. Координатные формы работают с переданными числами. Для игровых координат используйте диапазон 0..65535; экстремальные значения Integer и переполнение разности не являются поддерживаемыми координатами. Команда не обещает достижимость цели. Для движения нужен MoveXY/NewMoveXY и проверка его результата; стены могут сделать реальный путь длиннее.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 2. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetDistance`.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 3. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetX`, `GetY`.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 4. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 5. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetX`, `GetY`.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 6. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetHP`, `GetMaxHP`, `GetNotoriety`.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetDistance`.

#### 7. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetDistance`.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 8. GetDistance

Метод `GetDistance` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetDistance`.

#### 9. GetX

Метод `GetX` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetX`.

#### 10. GetY

Метод `GetY` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetY`.

#### 11. GetHP

Метод `GetHP` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetHP`.

#### 12. GetMaxHP

Метод `GetMaxHP` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMaxHP`.

#### 13. GetNotoriety

Метод `GetNotoriety` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetNotoriety`.

Итог внешней команды: Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль и диагональ на соседнюю клетку имеют расстояние 1. Высота Z и препятствия не учитываются. Для неизвестного serial форма с одним аргументом возвращает 0; для существующего объекта при отсутствии персонажа — 65535. Для неизвестного id1 форма с тремя аргументами использует (0,0), поэтому сначала проверяйте Exists(id1).


## Примеры

### Проверить дальность до цели

```vb
# Проверить дальность до цели
#
# Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска
# пути.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль и диагональ на соседнюю клетку
# имеют расстояние 1. Высота Z и препятствия не учитываются. Для неизвестного serial форма с
# одним аргументом возвращает 0; для существующего объекта при отсутствии персонажа — 65535. Для
# неизвестного id1 форма с тремя аргументами использует (0,0), поэтому сначала проверяйте
# Exists(id1).

SUB Main()
    # target — serial, не type. Проверка Exists не позволяет принять ноль неизвестного объекта за
    # близкую цель.
    # distance<=2 проверяет дальность по X/Y. Видимость и проходимость проверяются отдельно.

    # target — serial, не type. Проверка Exists не позволяет принять ноль неизвестного объекта за близкую цель.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- target — serial, не type. Проверка Exists не позволяет принять ноль неизвестного объекта за близкую цель.
- distance<=2 проверяет дальность по X/Y. Видимость и проходимость проверяются отдельно.

### Расстояние между двумя точками

```vb
# Расстояние между двумя точками
#
# Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска
# пути.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль и диагональ на соседнюю клетку
# имеют расстояние 1. Высота Z и препятствия не учитываются. Для неизвестного serial форма с
# одним аргументом возвращает 0; для существующего объекта при отсутствии персонажа — 65535. Для
# неизвестного id1 форма с тремя аргументами использует (0,0), поэтому сначала проверяйте
# Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Разности равны 3 и 4.
    # Результат равен 4, а не 7 и не евклидовым 5.

    # x1=100, y1=200, x2=103, y2=204. Разности равны 3 и 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Разбор параметров и выполнения:**

- x1=100, y1=200, x2=103, y2=204. Разности равны 3 и 4.
- Результат равен 4, а не 7 и не евклидовым 5.

### Начало из объекта и из своего персонажа

```vb
# Начало из объекта и из своего персонажа
#
# Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска
# пути.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль и диагональ на соседнюю клетку
# имеют расстояние 1. Высота Z и препятствия не учитываются. Для неизвестного serial форма с
# одним аргументом возвращает 0; для существующего объекта при отсутствии персонажа — 65535. Для
# неизвестного id1 форма с тремя аргументами использует (0,0), поэтому сначала проверяйте
# Exists(id1).

SUB Main()
    # Два аргумента x/y используют текущую позицию self. Три аргумента id1/x2/y2 позволяют явно
    # задать объект начала.
    # При неизменной позиции обе величины равны 3. Координаты должны оставаться в границах карты.

    # Два аргумента x/y используют текущую позицию self. Три аргумента id1/x2/y2 позволяют явно задать объект начала.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Разбор параметров и выполнения:**

- Два аргумента x/y используют текущую позицию self. Три аргумента id1/x2/y2 позволяют явно задать объект начала.
- При неизменной позиции обе величины равны 3. Координаты должны оставаться в границах карты.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
