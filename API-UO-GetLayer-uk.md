# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає фактичний шар екіпіровки предмета та перетворює його на ім'я шару Basic.

## Точний синтаксис

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

## Повертає

String — назва шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack". Нульовий шар, невідомий предмет чи self дають "Invalid". Невідомий ненульовий номер форматується як "0xNN". Це не serial, не graphic і не висота Z.

## Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetLayer

Читає фактичний шар екіпіровки предмета та перетворює його на ім'я шару Basic. Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері. Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetLayer`.

#### 2. GetLayer

Метод `GetLayer` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetLayer`.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetLayer`.

#### 3. GetLayer

Метод `GetLayer` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLayer`.

Підсумок зовнішньої команди: String – ім'я шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack". Нульовий шар, невідомий предмет чи self дають "Invalid". Невідомий ненульовий номер форматується як "0xNN". Це не serial, не graphic і не висота Z.


## Приклади

### Визначити шар предмета у правій руці

```vb
# Визначити шар предмета у правій руці
#
# Читає фактичний шар екіпіровки предмета та перетворює його на ім'я шару Basic.
#
# String — назва шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається
# перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack".
# Нульовий шар, невідомий предмет чи self дають "Invalid". Невідомий ненульовий номер
# форматується як "0xNN". Це не serial, не graphic і не висота Z.

SUB Main()
    # ObjAtLayer("Rhand") вибирає предмет на правій руці; 0 означає порожній слот.
    # GetLayer отримує serial знайденого предмета та повертає рядок "Rhand".

    # ObjAtLayer("Rhand") вибирає предмет на правій руці; 0 означає порожній слот.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ObjAtLayer("Rhand") вибирає предмет на правій руці; 0 означає порожній слот.
- GetLayer отримує serial знайденого предмета та повертає рядок "Rhand".

### Перевірити ім'я шару рюкзака

```vb
# Перевірити ім'я шару рюкзака
#
# Читає фактичний шар екіпіровки предмета та перетворює його на ім'я шару Basic.
#
# String — назва шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається
# перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack".
# Нульовий шар, невідомий предмет чи self дають "Invalid". Невідомий ненульовий номер
# форматується як "0xNN". Це не serial, не graphic і не висота Z.

SUB Main()
    # id="backpack" — serial рюкзак поточного персонажа.
    # Перевіряється канонічне ім'я Bpack, а чи не аліас Backpack.

    # id="backpack" — serial рюкзак поточного персонажа.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- id="backpack" — serial рюкзак поточного персонажа.
- Перевіряється канонічне ім'я Bpack, а чи не аліас Backpack.

### Обробити відсутність екіпірування

```vb
# Обробити відсутність екіпірування
#
# Читає фактичний шар екіпіровки предмета та перетворює його на ім'я шару Basic.
#
# String — назва шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається
# перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack".
# Нульовий шар, невідомий предмет чи self дають "Invalid". Невідомий ненульовий номер
# форматується як "0xNN". Це не serial, не graphic і не висота Z.

SUB Main()
    # lastobject має бути актуальним аліасом предмета.
    # Invalid означає нульовий шар. Саме собою це не доводить відсутність предмета: предмет у сумці
    # теж не екіпірований.

    # lastobject має бути актуальним аліасом предмета.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- lastobject має бути актуальним аліасом предмета.
- Invalid означає нульовий шар. Саме собою це не доводить відсутність предмета: предмет у сумці теж не екіпірований.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
