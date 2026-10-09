# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.

## Точний синтаксис

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Параметри

- `id` — Один аргумент: serial або аліас завантаженого об'єкта, відстань до якого потрібно отримати.
- `ObjID` — Один аргумент: serial або аліас завантаженого об'єкта, відстань до якого потрібно отримати.
- `x` — Два аргументи: світова точка призначення. Початком служать GetX(self), GetY(self).
- `y` — Два аргументи: світова точка призначення. Початком служать GetX(self), GetY(self).
- `id1` — У формі з трьома аргументами - serial/аліас об'єкта, координати якого є початком.
- `x1` — У формі із чотирма аргументами — координати початку. Жодний об'єкт для цієї форми не потрібен.
- `y1` — У формі із чотирма аргументами — координати початку. Жодний об'єкт для цієї форми не потрібен.
- `x2` — У формах із трьома/чотирма аргументами — координати кінця. Не плутайте їх із serial другого об'єкта.
- `y2` — У формах із трьома/чотирма аргументами — координати кінця. Не плутайте їх із serial другого об'єкта.

## Повертає

Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль та діагональ на сусідню клітину мають відстань 1. Висота Z та перешкоди не враховуються. Для невідомого serial форма з одним аргументом повертає 0; для існуючого об'єкта за відсутності персонажа 65535. Для невідомого id1 форма з трьома аргументами використовує (0,0), тому спочатку перевіряйте Exists(id1).

## Поведінка

- Форма з одним об'єктом використовує поточний центр розрахунку дальності World.RangeSize і останню позицію з черги кроків мобу, що рухається. Під час руху результат може відрізнятись від розрахунку через GetX/GetY.
- Координатні форми працюють із переданими числами. Для ігрових координат використовуйте діапазон 0..65535; екстремальні значення Integer і переповнення різниці не є координатами, що підтримуються.
- Команда не обіцяє досяжності мети. Для руху потрібен MoveXY/NewMoveXY та перевірка його результату; стіни можуть зробити реальний шлях довшим.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetDistance

Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху. Форма з одним об'єктом використовує поточний центр розрахунку дальності World.RangeSize і останню позицію з черги кроків мобу, що рухається. Під час руху результат може відрізнятись від розрахунку через GetX/GetY. Координатні форми працюють із переданими числами. Для ігрових координат використовуйте діапазон 0..65535; екстремальні значення Integer і переповнення різниці не є координатами, що підтримуються. Команда не обіцяє досяжності мети. Для руху потрібен MoveXY/NewMoveXY та перевірка його результату; стіни можуть зробити реальний шлях довшим.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 2. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetDistance`.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 3. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `GetX`, `GetY`.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 4. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 5. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `GetX`, `GetY`.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 6. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `GetHP`, `GetMaxHP`, `GetNotoriety`.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetDistance`.

#### 7. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetDistance`.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 8. GetDistance

Метод `GetDistance` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetDistance`.

#### 9. GetX

Метод `GetX` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 10. GetY

Метод `GetY` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 11. GetHP

Метод `GetHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetHP`.

#### 12. GetMaxHP

Метод `GetMaxHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetMaxHP`.

#### 13. GetNotoriety

Метод `GetNotoriety` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetNotoriety`.

Підсумок зовнішньої команди: Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль та діагональ на сусідню клітину мають відстань 1. Висота Z та перешкоди не враховуються. Для невідомого serial форма з одним аргументом повертає 0; для існуючого об'єкта за відсутності персонажа 65535. Для невідомого id1 форма з трьома аргументами використовує (0,0), тому спочатку перевіряйте Exists(id1).


## Приклади

### Перевірити дальність до мети

```vb
# Перевірити дальність до мети
#
# Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль та діагональ на сусідню клітину
# мають відстань 1. Висота Z та перешкоди не враховуються. Для невідомого serial форма з одним
# аргументом повертає 0; для існуючого об'єкта за відсутності персонажа 65535. Для невідомого
# id1 форма з трьома аргументами використовує (0,0), тому спочатку перевіряйте Exists(id1).

SUB Main()
    # target - serial, не type. Перевірка Exists не дозволяє прийняти нуль невідомого об'єкта за
    # близьку мету.
    # distance<=2 перевіряє дальність по X/Y. Видимість та прохідність перевіряються окремо.

    # target - serial, не type. Перевірка Exists не дозволяє прийняти нуль невідомого об'єкта за близьку мету.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- target - serial, не type. Перевірка Exists не дозволяє прийняти нуль невідомого об'єкта за близьку мету.
- distance<=2 перевіряє дальність по X/Y. Видимість та прохідність перевіряються окремо.

### Відстань між двома точками

```vb
# Відстань між двома точками
#
# Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль та діагональ на сусідню клітину
# мають відстань 1. Висота Z та перешкоди не враховуються. Для невідомого serial форма з одним
# аргументом повертає 0; для існуючого об'єкта за відсутності персонажа 65535. Для невідомого
# id1 форма з трьома аргументами використовує (0,0), тому спочатку перевіряйте Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Різниці рівні 3 та 4.
    # Результат дорівнює 4, а не 7 і не евклідовим 5.

    # x1=100, y1=200, x2=103, y2=204. Різниці рівні 3 та 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Пояснення параметрів і виконання:**

- x1=100, y1=200, x2=103, y2=204. Різниці рівні 3 та 4.
- Результат дорівнює 4, а не 7 і не евклідовим 5.

### Початок з об'єкта та зі свого персонажа

```vb
# Початок з об'єкта та зі свого персонажа
#
# Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.
#
# Integer — max(abs(x2-x1), abs(y2-y1)): горизонталь, вертикаль та діагональ на сусідню клітину
# мають відстань 1. Висота Z та перешкоди не враховуються. Для невідомого serial форма з одним
# аргументом повертає 0; для існуючого об'єкта за відсутності персонажа 65535. Для невідомого
# id1 форма з трьома аргументами використовує (0,0), тому спочатку перевіряйте Exists(id1).

SUB Main()
    # Два аргументи x/y використовують поточну позицію self. Три аргументи id1/x2/y2 дозволяють явно
    # задати об'єкт початку.
    # При постійній позиції обидві величини дорівнюють 3. Координати повинні залишатися в межах
    # картки.

    # Два аргументи x/y використовують поточну позицію self. Три аргументи id1/x2/y2 дозволяють явно задати об'єкт початку.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Пояснення параметрів і виконання:**

- Два аргументи x/y використовують поточну позицію self. Три аргументи id1/x2/y2 дозволяють явно задати об'єкт початку.
- При постійній позиції обидві величини дорівнюють 3. Координати повинні залишатися в межах картки.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
