# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється. Двоххаргументний виклик з ненумерованим текстом зберігає значення legacy і не додає статик у pathfinder.

## Точний синтаксис

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Параметри

- `StaticItem` — цифровий graphic чи legacy-текстове значення.
- `WorldNum` — індекс картки для запису чи локального статика.
- `graphic` — ID статика від `0` до `65535`.
- `z` — висота. При додаванні pathfinder значення обмежується діапазоном signed byte.
- `hue` — hue; при додаванні обмежується діапазоном від `0` до `65535`.
- `map` — індекс картки; для обробки менеджером діапазон обмежений `0`-`255`.
- `x` — Світова X користувача статика; Integer. Менеджер приймає координати всередині поточної завантаженої картки.
- `y` — Світова Y користувача статика; Integer. Менеджер приймає координати всередині поточної завантаженої картки.

## Повертає

Позитивний створений ID запис. Для шестипараметричної форми негативні `graphic`, `x`, `y` або `map`, а також `graphic` вище `65535` призводять до `-1`. ID можна передати до `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення запису legacy. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано на сервері.

## Поведінка

- - `UO.AddUserStatic('tree', 0)` - оскільки `tree` не є числом, зберігає пару вихідних значень як legacy-запис у стані runtime; pathfinder її не використовує.
- Двопараметричний виклик з числовим graphic додає статик цього graphic на поточні координати персонажа, з `z` персонажа та hue `0`.
- Шестипараметричний виклик додає статик із заданими graphic, координатами, висотою, hue та картою. Pathfinding враховує його тільки на активній карті та відповідно до прапорів graphic у клієнтських tiledata.

Ці записи локальні для клієнта скриптів: вони не створюють ігровий об'єкт, не надсилають запит на мережу і не змінюють дані shard'а.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється. Двоххаргументний виклик з ненумерованим текстом зберігає значення legacy і не додає статик у pathfinder. У цій стадії викликаються `GetX`, `GetY`, `GetZ`. Читається чи змінюється стан `NextUserStaticId`, `UserStatics`. Гілки помилки викидають NativeSubrutineException: умови наведені у коді. - `UO.AddUserStatic('tree', 0)` – оскільки `tree` не є числом, зберігає пару вихідних значень як legacy-запис у стані runtime; pathfinder її не використовує.
- Двопараметричний виклик з числовим graphic додає статик цього graphic на поточні координати персонажа, з `z` персонажа та hue `0`.
- Шестипараметричний виклик додає статик із заданими graphic, координатами, висотою, hue та картою. Pathfinding враховує його тільки на активній карті та відповідно до прапорів graphic у клієнтських tiledata.

Ці записи локальні для клієнта скриптів: вони не створюють ігровий об'єкт, не надсилають запит на мережу і не змінюють дані shard'а.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 3. AddUserStatic

Метод `AddUserStatic` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `AddUserStatic`. Читається чи змінюється стан `NextUserStaticId`, `UserStatics`.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `AddUserStatic`.

#### 4. AddUserStatic

Метод `AddUserStatic` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функція `AddUserStatic`.

#### 5. GetX

Метод `GetX` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 6. GetY

Метод `GetY` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 7. GetZ

Метод `GetZ` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetZ`.

#### 8. AddUserStatic

Метод `AddUserStatic` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `AddUserStatic`.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `AddUserStatic`.

Підсумок зовнішньої команди: Позитивний ID створеного запису. Для шестипараметричної форми негативні `graphic`, `x`, `y` або `map`, а також `graphic` вище `65535` призводять до `-1`. ID можна передати до `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення запису legacy. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано на сервері.


## Приклади

### Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.

```vb
# Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.
#
# Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується
# для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється.
# Двоххаргументний виклик з ненумерованим текстом зберігає значення legacy і не додає статик у
# pathfinder.
#
# Позитивний створений ID запис. Для шестипараметричної форми негативні `graphic`, `x`, `y` або
# `map`, а також `graphic` вище `65535` призводять до `-1`. ID можна передати до
# `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення
# запису legacy. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано
# на сервері.

SUB Main()
    # Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.

    # Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Пояснення параметрів і виконання:**

- Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.

### Числовий graphic додається до позиції персонажа на поточній карті.

```vb
# Числовий graphic додається до позиції персонажа на поточній карті.
#
# Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується
# для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється.
# Двоххаргументний виклик з ненумерованим текстом зберігає значення legacy і не додає статик у
# pathfinder.
#
# Позитивний створений ID запис. Для шестипараметричної форми негативні `graphic`, `x`, `y` або
# `map`, а також `graphic` вище `65535` призводять до `-1`. ID можна передати до
# `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення
# запису legacy. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано
# на сервері.

SUB Main()
    # Числовий graphic додається до позиції персонажа на поточній карті.

    # Числовий graphic додається до позиції персонажа на поточній карті.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Пояснення параметрів і виконання:**

- Числовий graphic додається до позиції персонажа на поточній карті.

### Очевидно додати локальний static graphic у вказану позицію та на вказану карту.

```vb
# Очевидно додати локальний static graphic у вказану позицію та на вказану карту.
#
# Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується
# для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється.
# Двоххаргументний виклик з ненумерованим текстом зберігає значення legacy і не додає статик у
# pathfinder.
#
# Позитивний створений ID запис. Для шестипараметричної форми негативні `graphic`, `x`, `y` або
# `map`, а також `graphic` вище `65535` призводять до `-1`. ID можна передати до
# `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення
# запису legacy. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано
# на сервері.

SUB Main()
    # Очевидно додати локальний static graphic у вказану позицію та на вказану карту.

    # Очевидно додати локальний static graphic у вказану позицію та на вказану карту.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Пояснення параметрів і виконання:**

- Очевидно додати локальний static graphic у вказану позицію та на вказану карту.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
