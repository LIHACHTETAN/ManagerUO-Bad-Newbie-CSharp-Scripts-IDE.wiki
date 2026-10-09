# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає кількість одиниць у одному стеку предмета.

## Точний синтаксис

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використовується self. Для цієї команди id обов'язковий.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використовується self. Для цієї команди id обов'язковий.

## Повертає

Integer – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000; одиночний предмет - 1. Для невідомого serial та для персонажа повертається 0. Це не число дочірніх предметів скрині та не ліміт items команди MassMove.

## Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetQuantity

Читає кількість одиниць у одному стеку предмета. Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається. Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetQuantity`.

#### 2. GetQuantity

Метод `GetQuantity` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetQuantity`.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetQuantity`.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

Метод `GetQuantity` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetQuantity`.

Підсумок зовнішньої команди: Integer – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000; одиночний предмет - 1. Для невідомого serial та для персонажа повертається 0. Це не число дочірніх предметів скрині та не ліміт items команди MassMove.


## Приклади

### Переглянути розмір знайденого чарки

```vb
# Переглянути розмір знайденого чарки
#
# Читає кількість одиниць у одному стеку предмета.
#
# Integer – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000;
# одиночний предмет - 1. Для невідомого serial та для персонажа повертається 0. Це не число
# дочірніх предметів скрині та не ліміт items команди MassMove.

SUB Main()
    # FindType шукає type золото будь-якого кольору в рюкзаку.
    # gold містить один serial, тому amount відноситься тільки до одного знайденого стосу.

    # FindType шукає type золото будь-якого кольору в рюкзаку.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindType шукає type золото будь-якого кольору в рюкзаку.
- gold містить один serial, тому amount відноситься тільки до одного знайденого стосу.

### Перевірити мінімальну кількість

```vb
# Перевірити мінімальну кількість
#
# Читає кількість одиниць у одному стеку предмета.
#
# Integer – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000;
# одиночний предмет - 1. Для невідомого serial та для персонажа повертається 0. Це не число
# дочірніх предметів скрині та не ліміт items команди MassMove.

SUB Main()
    # id=sample – останній використаний предмет.
    # 50 означає одиниці в даному стеку. Тут не підраховуються окремі 50 items.

    # id=sample – останній використаний предмет.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- id=sample – останній використаний предмет.
- 50 означає одиниці в даному стеку. Тут не підраховуються окремі 50 items.

### Відрізнити кількість стопок від одиниць

```vb
# Відрізнити кількість стопок від одиниць
#
# Читає кількість одиниць у одному стеку предмета.
#
# Integer – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000;
# одиночний предмет - 1. Для невідомого serial та для персонажа повертається 0. Це не число
# дочірніх предметів скрині та не ліміт items команди MassMove.

SUB Main()
    # FindCount відноситься до результатів останнього пошуку; GetQuantity – до одного serial.
    # Числа можуть відрізнятися. MassMove quantity обмежує цілі items, включаючи стоси.

    # FindCount відноситься до результатів останнього пошуку; GetQuantity – до одного serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindCount відноситься до результатів останнього пошуку; GetQuantity – до одного serial.
- Числа можуть відрізнятися. MassMove quantity обмежує цілі items, включаючи стоси.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
