# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом, кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває контейнери, не підбирає предмет та не атакує знайдену мету.

## Точний синтаксис

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Параметри

- `type` — Один graphic предмета або body персонажа: ціле число чи числове рядок. 0x0EED - золото; 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Один type 0x0190 не включає 0x0191. Для списку персонажів обох статей використовуйте GetMobiles із body="0x0190|0x0191"; маска в цей одиночний аргумент FindType не передається. Негативне значення або 0xFFFF знімає тип фільтра.
- `color` — Hue/колір: ціле число або числове рядок. -1 або 0xFFFF означає будь-який колір; 0 - саме hue 0. Особливість двоаргументної форми: рядки "ground", "backpack", "my" на другій позиції вибирають область пошуку замість кольору. "my" включає обхід завантажених підконтейнерів.
- `container` — Область пошуку: "ground" – світ, "backpack" – верхній рівень свого рюкзака, "my" – рюкзак із завантаженими підконтейнерами у короткій формі; також можна передати контейнер serial або збережене ім'я об'єкта. Контейнери не відкриваються автоматично. Розширені форми 7–14 аргументів перебирають прямий вміст заданого контейнера і немає прапора recursive.
- `range` — Четвертий аргумент чотирихаргументної форми: відстань у клітинах. Негативне значення використовує загальне налаштування FindDistance; 0 залишає лише збіги на тій же клітині. У предмета в контейнері враховується положення контейнера у світі.
- `distance` — Відстань у клітинах позиції 4 у формах від п'яти аргументів. -1 використовує FindDistance; число 0 і вище ставить явну межу. Це радіус пошуку, а чи не довжина прокладеного маршруту.
- `recursive` — ТІЛЬКИ п'ятий аргумент форми із п'яти аргументів: 1/TRUE — шукати також у завантажених підконтейнерах, 0/FALSE — лише верхній рівень. Це не notoriety. Перехід до форми із шести аргументів змінює сенс позиції 5.
- `notoriety` — Позиція 5 у формах 6–14 аргументів. Репутація персонажа: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Можна передати число, рядок "3|6" чи масив значень. -1, 0xFFFF або "any" відключає фільтр. При активному фільтрі предмети виключаються: вони не мають notoriety.
- `nearest` — Позиція 6: 1/TRUE — вибирати найближчого характеру, а в розширеній формі 7–14 — найближчого кандидата будь-якого дозволеного виду; за рівної дистанції використовується serial. 0/FALSE зберігає порядок перебору. У вигляді шести аргументів під час переходу до пошуку предметів використовується звичайний порядок пошуку предметів.
- `maxZ` — Позиція 7: максимальна абсолютна різниця висоти Z із власним персонажем. 0 - та ж висота; -1 бере FindVertical. Для предметів усередині контейнера перевіряється висота контейнера. Це не номер поверху.
- `mobileOnly` — Позиція 8: 1/TRUE - залишити лише персонажів та мобів; 0/FALSE - дозволити також предмети. Якщо аргумент відсутній, то FALSE.
- `itemOnly` — Позиція 9: 1/TRUE — залишити лише предмети; 0/FALSE - дозволити також персонажів. Якщо відсутня, то FALSE. Одночасні mobileOnly=TRUE та itemOnly=TRUE дають порожній результат.
- `includeIgnored` — Позиція 10: 1/TRUE - дозволити об'єкти з IgnoreList; 0/FALSE - виключити їх. Типово FALSE. Сам команда IgnoreList не змінює.
- `includeSelf` — Позиція 11: 1/TRUE - дозволити свого персонажа серед кандидатів mobile; 0/FALSE - виключити. Типово FALSE. На предмети впливає.
- `aliveOnly` — Позиція 12: 1/TRUE - виключити мертвих персонажів; 0/FALSE — дозволити обидва стани. Типово FALSE. Цей фільтр не перевіряє здоров'я предметів.
- `visibleOnly` — Позиція 13: 1/TRUE - Вимагати позитивну перевірку IsVisible; 0/FALSE - не використовувати її. Типово FALSE. Команда все одно працює лише з об'єктами, відомими клієнту.
- `nameMask` — Позиція 14: текстова частина імені без урахування регістру. Рядок "orc|troll" дозволяє будь-який з двох збігів; роздільниками також можуть бути кома і крапка з комою. Порожній рядок "any" або "-1" знімає фільтр. Це пошук підрядки, не регулярний вираз і не маска з *. Якщо аргумент відсутній, фільтр вимкнено.

## Повертає

String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до них.

## Поведінка

- Існують форми з 1–14 аргументами, але це не одна довга сигнатура з параметрами, що довільно пропускаються. Виберіть точний рядок синтаксису; аргументи передаються позиційно.
- Форми 1–5 використовують звичайний пошук та оновлюють FindItem/FindCount/список результатів. Для форм 6–14 використовуйте безпосередньо повернутий рядок: фільтрація персонажів виконується окремим шляхом та не обіцяє оновлення цих загальних значень.
- У коротких форм за замовчуванням пошук у світі, будь-який колір, відстань FindDistance, без рекурсії. Рядок "my" - спеціальна скорочена форма для рюкзака з підконтейнерами.
- Форма із шести аргументів спочатку шукає відповідного персонажа; за відсутності фільтра notoriety та відповідного персонажа можливий пошук предметів. Форми 7–14 об'єднують дозволених кандидатів та застосовують додаткові фільтри.
- Зміна кількості аргументів із п'яти на шість особливо важлива: recursive замінюється на notoriety, а nearest стає шостим аргументом. Значення 1 на позиції 5 означає innocent, а не рекурсивний обхід.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. FindType

Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом, кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває контейнери, не підбирає предмет та не атакує знайдену мету. Існують форми з 1–14 аргументами, але це не одна довга сигнатура з параметрами, що довільно пропускаються. Виберіть точний рядок синтаксису; аргументи передаються позиційно. Форми 1–5 використовують звичайний пошук та оновлюють FindItem/FindCount/список результатів. Для форм 6–14 використовуйте безпосередньо повернутий рядок: фільтрація персонажів виконується окремим шляхом та не обіцяє оновлення цих загальних значень. У коротких форм за замовчуванням пошук у світі, будь-який колір, відстань FindDistance, без рекурсії. Рядок "my" - спеціальна скорочена форма для рюкзака з підконтейнерами. Форма із шести аргументів спочатку шукає відповідного персонажа; за відсутності фільтра notoriety та відповідного персонажа можливий пошук предметів. Форми 7–14 поєднують дозволених кандидатів та застосовують додаткові фільтри. Зміна кількості аргументів із п'яти на шість особливо важлива: recursive замінюється на notoriety, а nearest стає шостим аргументом. Значення 1 на позиції 5 означає innocent, а не рекурсивний обхід.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 2. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 3. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 4. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `FindType`.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 5. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 6. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 7. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 8. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 9. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 10. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 11. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 12. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `FindType`.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindType`.

#### 13. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 14. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 15. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 16. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 17. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 18. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 19. Register

Метод `Register` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 20. FindType

Метод `FindType` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `IgnoreTypeLists`, `SelectedIgnoreList`.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindType`.

Результат зовнішньої команди: String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до них.


## Приклади

### Знайти золото у верхньому рівні рюкзака та обробити відсутність результату

```vb
# Знайти золото у верхньому рівні рюкзака та обробити відсутність результату
#
# Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом,
# кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial
# обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває
# контейнери, не підбирає предмет та не атакує знайдену мету.
#
# String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат
# порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до
# них.

SUB Main()
    # 1: type = 0x0EED - шукаємо золото.
    # 2: color=-1 - будь-який hue.
    # 3: container="backpack" — лише прямий вміст свого рюкзака.
    # gold отримує рядок serial. Перевірка gold="" відокремлює відсутність предмета від знайденого
    # об'єкта. Info(gold) виводить інформацію; золото не переміщується.

    # 1: type = 0x0EED - шукаємо золото.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1: type = 0x0EED - шукаємо золото.
- 2: color=-1 - будь-який hue.
- 3: container="backpack" — лише прямий вміст свого рюкзака.
- gold отримує рядок serial. Перевірка gold="" відокремлює відсутність предмета від знайденого об'єкта. Info(gold) виводить інформацію; золото не переміщується.

### Рекурсивно шукати предмет у завантажених сумках рюкзака

```vb
# Рекурсивно шукати предмет у завантажених сумках рюкзака
#
# Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом,
# кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial
# обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває
# контейнери, не підбирає предмет та не атакує знайдену мету.
#
# String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат
# порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до
# них.

SUB Main()
    # 1: wantedType містить graphic 0x0EED.
    # 2: -1 знімає колірний фільтр.
    # 3: "backpack" вибирає кореневий контейнер.
    # 4: -1 використовує поточний FindDistance.
    # 5: recursive=1 включає обхід підконтейнерів; це п'ятиаргументна форма. Вміст закритої сумки,
    # який сервер ще не надіслав, не завантажується.
    # AddObject зберігає знайдений serial під ім'ям found_gold лише після перевірки результату.

    # 1: wantedType містить graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1: wantedType містить graphic 0x0EED.
- 2: -1 знімає колірний фільтр.
- 3: "backpack" вибирає кореневий контейнер.
- 4: -1 використовує поточний FindDistance.
- 5: recursive=1 включає обхід підконтейнерів; це п'ятиаргументна форма. Вміст закритої сумки, який сервер ще не надіслав, не завантажується.
- AddObject зберігає знайдений serial під ім'ям found_gold лише після перевірки результату.

### Знайти найближчого персонажа з однією з двох репутацій

```vb
# Знайти найближчого персонажа з однією з двох репутацій
#
# Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом,
# кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial
# обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває
# контейнери, не підбирає предмет та не атакує знайдену мету.
#
# String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат
# порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до
# них.

SUB Main()
    # 1: body=-1 дозволяє будь-який body.
    # 2: color=-1 дозволяє будь-який колір.
    # 3: "ground" означає завантажені світові об'єкти.
    # 4: radius=10 обмежує відстань десятьма клітинами.
    # 5: reputation="3|6" - attackable або murderer. Це notoriety, не recursive.
    # 6: nearest=1 просить обрати найближчого. Фільтр репутації виключає предмети. Приклад лише
    # показує інформацію та не атакує мету.

    # 1: body=-1 дозволяє будь-який body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1: body=-1 дозволяє будь-який body.
- 2: color=-1 дозволяє будь-який колір.
- 3: "ground" означає завантажені світові об'єкти.
- 4: radius=10 обмежує відстань десятьма клітинами.
- 5: reputation="3|6" - attackable або murderer. Це notoriety, не recursive.
- 6: nearest=1 просить обрати найближчого. Фільтр репутації виключає предмети. Приклад лише показує інформацію та не атакує мету.

### Усі чотирнадцять параметрів: живий видимий моб з відповідним ім'ям

```vb
# Усі чотирнадцять параметрів: живий видимий моб з відповідним ім'ям
#
# Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом,
# кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial
# обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває
# контейнери, не підбирає предмет та не атакує знайдену мету.
#
# String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат
# порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до
# них.

SUB Main()
    # 1 body=-1 та 2 hue=-1 не обмежують тип та колір.
    # 3 scope="ground" - пошук у світі; 4 radius = 5 - не далі п'яти клітин.
    # 5 reputation=-1 дозволяє будь-яку notoriety; 6 nearest=1 вибирає найближчого.
    # 7 maxZ=16 дозволяє абсолютну різницю висоти до 16 одиниць.
    # 8 mobileOnly=1 виключає предмети; 9 itemOnly=0 не забороняє мобів.
    # 10 includeIgnored=0 зберігає дію IgnoreList.
    # 11 includeSelf=0 виключає свого персонажа.
    # 12 aliveOnly=1 та 13 visibleOnly=1 залишають живих видимих кандидатів.
    # 14 names="orc|troll" вимагає підрядку orc або troll у вже відомому клієнту імені. Усі фільтри
    # повинні виконуватись одночасно.

    # 1 body=-1 та 2 hue=-1 не обмежують тип та колір.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1 body=-1 та 2 hue=-1 не обмежують тип та колір.
- 3 scope="ground" - пошук у світі; 4 radius = 5 - не далі п'яти клітин.
- 5 reputation=-1 дозволяє будь-яку notoriety; 6 nearest=1 вибирає найближчого.
- 7 maxZ=16 дозволяє абсолютну різницю висоти до 16 одиниць.
- 8 mobileOnly=1 виключає предмети; 9 itemOnly=0 не забороняє мобів.
- 10 includeIgnored=0 зберігає дію IgnoreList.
- 11 includeSelf=0 виключає свого персонажа.
- 12 aliveOnly=1 та 13 visibleOnly=1 залишають живих видимих кандидатів.
- 14 names="orc|troll" вимагає підрядку orc або troll у вже відомому клієнту імені. Усі фільтри повинні виконуватись одночасно.

### Скорочена форма пошуку в рюкзаку

```vb
# Скорочена форма пошуку в рюкзаку
#
# Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом,
# кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial
# обраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває
# контейнери, не підбирає предмет та не атакує знайдену мету.
#
# String: наприклад, "0x40001234". Якщо нічого не знайдено – "". Перевіряйте результат
# порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до
# них.

SUB Main()
    # 1 wantedType = 0x0EED - золото.
    # 2 "my" — спеціальний рядок двоаргументної форми: вибирає рюкзак, включає рекурсію та будь-який
    # колір. Тут другий аргумент не є hue.
    # Для верхнього рівня замість "my" передайте "backpack"; для світу - "ground". Число на другій
    # позиції, навпаки, буде кольоровим фільтром.

    # 1 wantedType = 0x0EED - золото.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1 wantedType = 0x0EED - золото.
- 2 "my" — спеціальний рядок двоаргументної форми: вибирає рюкзак, включає рекурсію та будь-який колір. Тут другий аргумент не є hue.
- Для верхнього рівня замість "my" передайте "backpack"; для світу - "ground". Число на другій позиції, навпаки, буде кольоровим фільтром.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
