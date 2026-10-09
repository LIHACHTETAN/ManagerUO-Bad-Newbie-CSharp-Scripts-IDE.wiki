# UO.GetEquipment

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає список екіпірування на ненульових шарах об'єкта.

## Точний синтаксис

```text
UO.GetEquipment(ID:Any) -> Any
```

## Параметри

- `ID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Рядки my/backpack вибирають рюкзак. Тільки явні 0, "0" або "ground" вибирають землю. Невідомий аліас, відсутній рюкзак, негативний ID або невідповідний вигляд значення дають порожній масив.

## Повертає

Array<Integer> — serial кожного предмета, у якого Container дорівнює ID і Layer не дорівнює Invalid. Для ground/0 повертається порожній Array. Без записів повертається пустий Array. Список містить ID, не type та не шари.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Немає рекурсивного обходу вкладених сумок, сортування на відстані, фільтра Ignore або FindDistance/FindVertical. Зйомка звичайного FindType не змінюється.
- GetEquipment(self) включає рюкзак та інші відомі ненульові шари; сам факт шару не означає зброю або броню. GetContent(self) може включати екіпірування, оскільки його батько - персонаж.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає список екіпірування на ненульових шарах об'єкта. У цій стадії викликаються `GetEquipment`, `GetContent`. Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера. Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial). Немає рекурсивного обходу вкладених сумок, сортування на відстані, фільтра Ignore або FindDistance/FindVertical. Зйомка звичайного FindType не змінюється. GetEquipment(self) включає рюкзак та інші відомі ненульові шари; сам факт шару не означає зброю або броню. GetContent(self) може включати екіпірування, оскільки його батько - персонаж.

```csharp
case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetObject

Метод `GetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 3. GetObject

Метод `GetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 4. GetObject

Метод `GetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetObject`.

#### 5. GetObject

Метод `GetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; функція `GetObject`.

#### 6. GetEquipment

Метод `GetEquipment` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetEquipment`.

#### 7. GetContent

Метод `GetContent` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetContent`.

Підсумок зовнішньої команди: Array<Integer> - serial кожного предмета, у якого Container дорівнює ID і Layer не дорівнює Invalid. Для ground/0 повертається порожній Array. Без записів повертається пустий Array. Список містить ID, не type та не шари.


## Приклади

### Отримати розмір списку

```vb
# Отримати розмір списку
#
# Читає список екіпірування на ненульових шарах об'єкта.
#
# Array<Integer> — serial кожного предмета, у якого Container дорівнює ID і Layer не дорівнює
# Invalid. Для ground/0 повертається порожній Array. Без записів повертається пустий Array.
# Список містить ID, не type та не шари.

SUB Main()
    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    # Довжина – число записів/ID. Це не сума Amount у стосах. Порожній список дає 0.

    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    VAR items = UO.GetEquipment('self')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
- Довжина – число записів/ID. Це не сума Amount у стосах. Порожній список дає 0.

### Обійти всі знайдені ID

```vb
# Обійти всі знайдені ID
#
# Читає список екіпірування на ненульових шарах об'єкта.
#
# Array<Integer> — serial кожного предмета, у якого Container дорівнює ID і Layer не дорівнює
# Invalid. Для ground/0 повертається порожній Array. Без записів повертається пустий Array.
# Список містить ID, не type та не шари.

SUB Main()
    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    # items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за
    # останнім індексом.

    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    VAR items = UO.GetEquipment('self')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

### Перевірити перший запис перед читанням

```vb
# Перевірити перший запис перед читанням
#
# Читає список екіпірування на ненульових шарах об'єкта.
#
# Array<Integer> — serial кожного предмета, у якого Container дорівнює ID і Layer не дорівнює
# Invalid. Для ground/0 повертається порожній Array. Без записів повертається пустий Array.
# Список містить ID, не type та не шари.

SUB Main()
    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    # Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного
    # сортування означає близькість.

    # ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
    VAR items = UO.GetEquipment('self')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ID = "self" - поточний персонаж, відбираються його прямі предмети з ненульовим Layer.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

---

[ru](API-UO-GetEquipment) · [en](API-UO-GetEquipment-en) · [uk](API-UO-GetEquipment-uk) · [de](API-UO-GetEquipment-de) · [fr](API-UO-GetEquipment-fr) · [it](API-UO-GetEquipment-it) · [es](API-UO-GetEquipment-es) · [zh-tw](API-UO-GetEquipment-zh-tw) · [ja](API-UO-GetEquipment-ja) · [ko](API-UO-GetEquipment-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
