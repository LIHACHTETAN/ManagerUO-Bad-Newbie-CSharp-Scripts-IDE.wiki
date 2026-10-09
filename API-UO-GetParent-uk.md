# UO.GetParent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає безпосереднього батька предмета.

## Точний синтаксис

```text
UO.GetParent(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повертає

Integer - serial контейнера/персонажу-власника. Для предмета землі це 0 або -1 (біти 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

## Поведінка

- Читається поле Container локального предмета без рекурсивного обходу та звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає безпосереднього батька предмета. У цій стадії викликаються `ContainerOf`. Читається поле Container локального предмета без рекурсивного обходу та звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

```csharp
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ContainerOf

Метод `ContainerOf` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ContainerOf`.

Підсумок зовнішньої команди: Integer - serial контейнера/персонажа-власника. Для предмета землі це 0 або -1 (біти 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.


## Приклади

### Дізнатися контейнер предмета

```vb
# Дізнатися контейнер предмета
#
# Читає безпосереднього батька предмета.
#
# Integer - serial контейнера/персонажу-власника. Для предмета землі це 0 або -1 (біти
# 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic
# контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # item - serial знайденої стопки. type=0x0EED передається лише FindType.
    # parent означає безпосередній рюкзак, не персонажа, в якому знаходиться рюкзак.

    # item - serial знайденої стопки. type=0x0EED передається лише FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.GetParent(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- item - serial знайденої стопки. type=0x0EED передається лише FindType.
- parent означає безпосередній рюкзак, не персонажа, в якому знаходиться рюкзак.

### Дізнатись власника рюкзака

```vb
# Дізнатись власника рюкзака
#
# Читає безпосереднього батька предмета.
#
# Integer - serial контейнера/персонажу-власника. Для предмета землі це 0 або -1 (біти
# 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic
# контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # Аргументом є рюкзак.
    # Батьком екіпірованого рюкзака буде персонаж serial.

    # Аргументом є рюкзак.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.GetParent(bag)))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументом є рюкзак.
- Батьком екіпірованого рюкзака буде персонаж serial.

### Перевірити предмет на землі

```vb
# Перевірити предмет на землі
#
# Читає безпосереднього батька предмета.
#
# Integer - serial контейнера/персонажу-власника. Для предмета землі це 0 або -1 (біти
# 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic
# контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # GetContent("ground") дає ID предметів поза контейнерами.
    # Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення
    # положення предмета.

    # GetContent("ground") дає ID предметів поза контейнерами.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.GetParent(item)))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetContent("ground") дає ID предметів поза контейнерами.
- Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення положення предмета.

---

[ru](API-UO-GetParent) · [en](API-UO-GetParent-en) · [uk](API-UO-GetParent-uk) · [de](API-UO-GetParent-de) · [fr](API-UO-GetParent-fr) · [it](API-UO-GetParent-it) · [es](API-UO-GetParent-es) · [zh-tw](API-UO-GetParent-zh-tw) · [ja](API-UO-GetParent-ja) · [ko](API-UO-GetParent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
