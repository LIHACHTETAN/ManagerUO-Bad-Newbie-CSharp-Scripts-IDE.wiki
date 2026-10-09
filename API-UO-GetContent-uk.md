# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає прямий вміст контейнера або завантажених предметів на землі.

## Точний синтаксис

```text
UO.GetContent(ID:Any) -> Any
```

## Параметри

- `ID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Рядки my/backpack вибирають рюкзак. Тільки явні 0, "0" або "ground" вибирають землю. Невідомий аліас, відсутній рюкзак, негативний ID або невідповідний вигляд значення дають порожній масив.

## Повертає

Array<Integer> — serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів повертається пустий Array. Список містить ID, не type і шари.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Немає рекурсивного обходу вкладених сумок, сортування на відстані, фільтра Ignore або FindDistance/FindVertical. Зйомка звичайного FindType не змінюється.
- Невідкрита скриня може бути порожньою: відсутність отриманих даних не доводить порожнечу на сервері. Спочатку використовуйте відкриття контейнера та дочекайтеся його вмісту.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає прямий вміст контейнера або завантажених предметів на землі. У цій стадії викликаються `GetEquipment`, `GetContent`. Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера. Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial). Немає рекурсивного обходу вкладених сумок, сортування на відстані, фільтра Ignore або FindDistance/FindVertical. Зйомка звичайного FindType не змінюється. Невідкрита скриня може бути порожньою: відсутність отриманих даних не доводить порожнечу на сервері. Спочатку використовуйте відкриття контейнера та дочекайтеся його вмісту.

```csharp
case "getcontent":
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

Підсумок зовнішньої команди: Array <Integer> - serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів повертається пустий Array. Список містить ID, не type і шари.


## Приклади

### Отримати розмір списку

```vb
# Отримати розмір списку
#
# Читає прямий вміст контейнера або завантажених предметів на землі.
#
# Array<Integer> — serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза
# контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів
# повертається пустий Array. Список містить ID, не type і шари.

SUB Main()
    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    # Довжина – число записів/ID. Це не сума Amount у стосах. Порожній список дає 0.

    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
- Довжина – число записів/ID. Це не сума Amount у стосах. Порожній список дає 0.

### Обійти всі знайдені ID

```vb
# Обійти всі знайдені ID
#
# Читає прямий вміст контейнера або завантажених предметів на землі.
#
# Array<Integer> — serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза
# контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів
# повертається пустий Array. Список містить ID, не type і шари.

SUB Main()
    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    # items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за
    # останнім індексом.

    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

### Перевірити перший запис перед читанням

```vb
# Перевірити перший запис перед читанням
#
# Читає прямий вміст контейнера або завантажених предметів на землі.
#
# Array<Integer> — serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза
# контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів
# повертається пустий Array. Список містить ID, не type і шари.

SUB Main()
    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    # Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного
    # сортування означає близькість.

    # ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
    VAR items = UO.GetContent('backpack')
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

- ID="backpack" – рюкзак поточного персонажа, тільки прямі вкладені предмети.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

### Отримати всі завантажені предмети землі

```vb
# Отримати всі завантажені предмети землі
#
# Читає прямий вміст контейнера або завантажених предметів на землі.
#
# Array<Integer> — serial кожного прямого дочірнього предмета. Для ground/0 – предмети поза
# контейнерами; враховуються обидві звичайні позначки землі 0 та 0xFFFFFFFF. Без записів
# повертається пустий Array. Список містить ID, не type і шари.

SUB Main()
    # ID="ground" явно вибирає землю. NPC/гравці не включаються до цього списку.
    # Радіус пошуку не обмежується FindDistance. Для фільтра type та відстані є
    # GetWorldItems(type,color,distance).

    # ID="ground" явно вибирає землю. NPC/гравці не включаються до цього списку.
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**Пояснення параметрів і виконання:**

- ID="ground" явно вибирає землю. NPC/гравці не включаються до цього списку.
- Радіус пошуку не обмежується FindDistance. Для фільтра type та відстані є GetWorldItems(type,color,distance).

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
