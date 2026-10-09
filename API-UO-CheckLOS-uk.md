# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє локальну прохідність лінії між двома точками картки через CheckPortableLineOfSight.

## Точний синтаксис

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Параметри

- `Xfrom` — Вихідний X: 0..65535.
- `Yfrom` — Вихідний Y: 0..65535.
- `Zfrom` — Початкова Z, Integer.
- `Xto` — Кінцевий X: 0..65535.
- `Yto` — Кінцевий Y: 0..65535.
- `Zto` — Кінцева Z, Integer.
- `WorldNum` — 0..255. Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.

## Повертає

Integer 1 — локальний промінь досягнув X/Y і кінцева висота відрізняється від Zto не більше ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.

## Поведінка

- Промінь йде алгоритмом Bresenham, максимум кроків 4096. На кожній клітині враховуються BadLocations, CheckWorldStep та повернена висота.
- При LosOptions != 0 додатково використовується CheckLosCell; біт 0x100 перевіряє обидві бічні клітини діагоналі. Перевірка локальної геометрії не засвідчує правила LOS конкретного сервера і не переміщає.
- Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.
- Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.
- CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Перевіряє локальну прохідність лінії між двома точками картки через CheckPortableLineOfSight. Промінь йде алгоритмом Bresenham, максимум кроків 4096. На кожній клітині враховуються BadLocations, CheckWorldStep та повернена висота. При LosOptions != 0 додатково використовується CheckLosCell; біт 0x100 перевіряє обидві бічні клітини діагоналі. Перевірка локальної геометрії не засвідчує правила LOS конкретного сервера і не переміщає.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Метод `CheckPortableLineOfSight` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `CheckWorldStep`, `CheckLosCell`. Читається чи змінюється стан `BadLocations`, `LosOptions`.

Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.

```csharp
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)
        {
            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue
                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue
                || map < 0 || map > byte.MaxValue)
                return false;
            int x = fromX;
            int y = fromY;
            int z = fromZ;
            int dx = Math.Abs(toX - fromX);
            int dy = Math.Abs(toY - fromY);
            int sx = fromX < toX ? 1 : -1;
            int sy = fromY < toY ? 1 : -1;
            int error = dx - dy;
            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)
            {
                int oldX = x;
                int oldY = y;
                int twice = error * 2;
                if (twice > -dy) { error -= dy; x += sx; }
                if (twice < dx) { error += dx; y += sy; }
                if (state.BadLocations.Contains(x + "," + y)) return false;
                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);
                if (step.Length == 0 || step[0] == 0) return false;
                if (step.Length > 1) z = step[1];

                int losOptions = state.LosOptions;
                if (losOptions != 0)
                {
                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)
                        return false;

                    // Sphere corner-check compatibility: for diagonal ray steps,
                    // optionally require both adjacent cardinal cells to remain clear.
                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)
                    {
                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0
                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)
                            return false;
                    }
                }
            }
            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;
        }
```

Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Метод `CheckWorldStep` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.

```csharp
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)
            {
                return new[] { 0, currentZ };
            }

            // Validate before the identity shortcut and before coordinate arithmetic.
            // Otherwise an absent map cell can report success without touching terrain.
            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue
                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue
                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue
                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2
                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0
                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]
                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])
                return new[] { 0, currentZ };

            int deltaX = destinationX - currentX;
            int deltaY = destinationY - currentY;
            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)
                return new[] { 0, currentZ };

            int dx = Math.Sign(deltaX);
            int dy = Math.Sign(deltaY);
            int direction = dx == 0
                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)
                : dy == 0
                    ? (dx > 0 ? 2 : 6)
                    : dx > 0
                        ? (dy < 0 ? 1 : 3)
                        : (dy > 0 ? 5 : 7);
            if (direction < 0) return new[] { 1, currentZ };

            Direction actualDirection = (Direction)direction;
            int x = currentX;
            int y = currentY;
            sbyte z = (sbyte)currentZ;
            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)
                && x == destinationX && y == destinationY;
            return new[] { passable ? 1 : 0, (int)z };
        });
```

CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CheckWorldStep`.

#### 4. CheckLosCell

Метод `CheckLosCell` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.

```csharp
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;

            int algorithm = options & 0xFF;
            if (algorithm < 1 || algorithm > 4)
                algorithm = 3;
            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);
            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;

            bool Blocks(StaticTiles data, int tileZ)
            {
                int height = Math.Max(1, (int)data.Height);
                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;
                if (!overlapsRay)
                    return false;
                if (data.IsWindow && allowWindow)
                    return false;
                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;
            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                {
                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)
                        return 0;
                    continue;
                }

                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))
                    return 0;
                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))
                    return 0;
                if (tile is Item item && Blocks(item.ItemData, item.Z))
                    return 0;
            }

            return 1;
        });
```

CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CheckLosCell`.

Підсумок зовнішньої команди: Integer 1 — локальний промінь досягнув X/Y і кінцева висота відрізняється від Zto не більше ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.


## Приклади

### Лінія на поточній клітці

```vb
# Лінія на поточній клітці
#
# Перевіряє локальну прохідність лінії між двома точками картки через CheckPortableLineOfSight.
#
# Integer 1 — локальний промінь досягнув X/Y і кінцева висота відрізняється від Zto не більше
# ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.

SUB Main()
    # Однакові точки проходять при допустимих X/Y/map.

    # Однакові точки проходять при допустимих X/Y/map.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Пояснення параметрів і виконання:**

- Однакові точки проходять при допустимих X/Y/map.

### Перевірка сусідньої клітки

```vb
# Перевірка сусідньої клітки
#
# Перевіряє локальну прохідність лінії між двома точками картки через CheckPortableLineOfSight.
#
# Integer 1 — локальний промінь досягнув X/Y і кінцева висота відрізняється від Zto не більше
# ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.

SUB Main()
    # Висота та прохідність сусідньої клітини читаються з локальної карти.

    # Висота та прохідність сусідньої клітини читаються з локальної карти.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Пояснення параметрів і виконання:**

- Висота та прохідність сусідньої клітини читаються з локальної карти.

### Неприпустима координата

```vb
# Неприпустима координата
#
# Перевіряє локальну прохідність лінії між двома точками картки через CheckPortableLineOfSight.
#
# Integer 1 — локальний промінь досягнув X/Y і кінцева висота відрізняється від Zto не більше
# ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.

SUB Main()
    # Негативний X відхиляється з результатом 0 без проходу картою.

    # Негативний X відхиляється з результатом 0 без проходу картою.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Пояснення параметрів і виконання:**

- Негативний X відхиляється з результатом 0 без проходу картою.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
