# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає безпосереднього батька предмета.

## Точний синтаксис

```text
UO.ContainerOf(name:Any) -> String
```

## Параметри

- `name` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повертає

String виду "0x40001234" — serial контейнера/персонажа-власника. Для предмета землі це "0x00000000" чи "0xFFFFFFFF". Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

## Поведінка

- Читається поле Container локального предмета без рекурсивного обходу та звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ContainerOf

Читає безпосереднього батька предмета. У цій стадії викликаються `ContainerOf`. Читається поле Container локального предмета без рекурсивного обходу та звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ContainerOf`.

#### 2. ContainerOf

Метод `ContainerOf` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ContainerOf`.

Підсумок зовнішньої команди: String виду "0x40001234" - serial контейнера/персонажа-власника. Для предмета землі це "0x00000000" чи "0xFFFFFFFF". Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.


## Приклади

### Дізнатися контейнер предмета

```vb
# Дізнатися контейнер предмета
#
# Читає безпосереднього батька предмета.
#
# String виду "0x40001234" — serial контейнера/персонажа-власника. Для предмета землі це
# "0x00000000" чи "0xFFFFFFFF". Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не
# graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # item - serial знайденої стопки. type=0x0EED передається лише FindType.
    # parent означає безпосередній рюкзак, не персонажа, в якому знаходиться рюкзак.

    # item - serial знайденої стопки. type=0x0EED передається лише FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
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
# String виду "0x40001234" — serial контейнера/персонажа-власника. Для предмета землі це
# "0x00000000" чи "0xFFFFFFFF". Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не
# graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # Аргументом є рюкзак.
    # Батьком екіпірованого рюкзака буде персонаж serial.

    # Аргументом є рюкзак.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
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
# String виду "0x40001234" — serial контейнера/персонажа-власника. Для предмета землі це
# "0x00000000" чи "0xFFFFFFFF". Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не
# graphic контейнера, не ID самого предмета та не кореневий власник вкладеної сумки.

SUB Main()
    # GetContent("ground") дає ID предметів поза контейнерами.
    # Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення
    # положення предмета.

    # GetContent("ground") дає ID предметів поза контейнерами.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetContent("ground") дає ID предметів поза контейнерами.
- Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення положення предмета.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
