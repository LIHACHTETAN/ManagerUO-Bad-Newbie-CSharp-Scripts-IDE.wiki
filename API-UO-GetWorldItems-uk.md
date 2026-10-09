# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає масив ID предметів світу чи обраного контейнера.

## Точний синтаксис

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Параметри

- `type` — Перший аргумент фільтрованої форми: graphic/type, -1 або 0xFFFF - будь-який. Це не serial. Без будь-яких аргументів використовується окрема форма без фільтрації.
- `color` — Hue; за замовчуванням -1, будь-який колір. 0xFFFF також допускає будь-який hue.
- `distance` — Радіус у клітинах X/Y. Негативне значення або відсутність використовують FindDistance; 0 означає ту ж клітину. Для контейнера перевіряється відстань до контейнера, чи не його внутрішні X/Y.
- `container` — За умовчанням земля. ground, числові 0/1 та їх рядки - земля. backpack, my та числовий -1 – прямий вміст рюкзака. Serial/hex-рядок/аліас контейнера - його прямий вміст; self вибирає предмети, чий батько персонаж. Невідоме ім'я та відсутній рюкзак дають порожній масив, не землю.
- `nearest` — Типово FALSE. TRUE сортує по відстані, потім по числовому serial. Для одного контейнера відстань у всіх результатів однакова.
- `maxZ` — Допустима різниця висот щодо self. Негативне значення або відсутність використовують FindVertical; 0 вимагає таку ж висоту. У контейнері береться висота контейнера.

## Повертає

Array<Integer> — serial/ID предметів, не type, координати або Amount. Порожній Array без збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без Ignore/дальності/висоти; GetWorldItems(type,...) використовує перелічені фільтри та Ignore. NPC/гравці не включаються до жодної форми.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Знімок FindItem/FindCount/GetFoundItems не змінюється. Команда не відкриває контейнер і не оминає вкладені сумки.
- Для вимкнення обмежень недостатньо -1: це вибір поточного налаштування, а не нескінченного радіусу. Вкажіть необхідне distance/maxZ або використовуйте форму без аргументів для всіх завантажених предметів землі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Повертає масив ID предметів світу чи обраного контейнера.

Зареєстровані форми:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.

Перевірений фрагмент C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).

Перевірений фрагмент C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCompactSearchApi`.

#### 3. GetWorldItems

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Знімок FindItem/FindCount/GetFoundItems не змінюється. Команда не відкриває контейнер і не оминає вкладені сумки.

Перевірений фрагмент C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWorldItems`.

#### 4. GetFindVertical

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для вимкнення обмежень недостатньо -1: це вибір поточного налаштування, а не нескінченного радіусу. Вкажіть потрібну невід'ємну distance/maxZ або використовуйте форму без аргументів для всіх завантажених предметів землі.

Перевірений фрагмент C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetFindVertical`.

Array<Integer> — serial/ID предметів, не type, координати або Amount. Порожній Array без збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без Ignore/дальності/висоти; GetWorldItems(type,...) використовує перелічені фільтри та Ignore. NPC/гравці не включаються до жодної форми.


## Приклади

### Порахувати всі завантажені предмети землі

```vb
# Порахувати всі завантажені предмети землі
#
# Повертає масив ID предметів світу чи обраного контейнера.
#
# Array<Integer> — serial/ID предметів, не type, координати або Amount. Порожній Array без
# збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без
# Ignore/дальність/висота; GetWorldItems(type,...) використовує перелічені фільтри та Ignore.
# NPC/гравці не включаються до жодної форми.

SUB Main()
    # Параметрів немає: спеціальна форма без фільтрів.
    # Результат не означає всі предмети картки чи сервера. Ignore тут не застосовується.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- Параметрів немає: спеціальна форма без фільтрів.
- Результат не означає всі предмети картки чи сервера. Ignore тут не застосовується.

### Знайти найближчу стопку потрібного типу та кольору

```vb
# Знайти найближчу стопку потрібного типу та кольору
#
# Повертає масив ID предметів світу чи обраного контейнера.
#
# Array<Integer> — serial/ID предметів, не type, координати або Amount. Порожній Array без
# збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без
# Ignore/дальність/висота; GetWorldItems(type,...) використовує перелічені фільтри та Ignore.
# NPC/гравці не включаються до жодної форми.

SUB Main()
    # type = 0x0EED - золото, color = -1 - будь-який; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # Перший запис — найближчий предмет, що не ігнорується; відстань не перевіряє стіни або
    # доступність перенесення.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- type = 0x0EED - золото, color = -1 - будь-який; distance=5, container=ground, nearest=TRUE, maxZ=3.
- Перший запис — найближчий предмет, що не ігнорується; відстань не перевіряє стіни чи доступність перенесення.

### Порахувати прямий вміст рюкзака

```vb
# Порахувати прямий вміст рюкзака
#
# Повертає масив ID предметів світу чи обраного контейнера.
#
# Array<Integer> — serial/ID предметів, не type, координати або Amount. Порожній Array без
# збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без
# Ignore/дальність/висота; GetWorldItems(type,...) використовує перелічені фільтри та Ignore.
# NPC/гравці не включаються до жодної форми.

SUB Main()
    # Будь-які type/color; my вибирає рюкзак. Відстань 20 та перепад Z 255 відносяться до контейнера.
    # FALSE зберігає вихідний порядок.
    # Вважаються прямі items, не одиниці в стопках і вміст вкладених сумок. Без рюкзака
    # повертається порожній Array.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- Будь-які type/color; my вибирає рюкзак. Відстань 20 та перепад Z 255 відносяться до контейнера. FALSE зберігає вихідний порядок.
- Вважаються прямі items, не одиниці в стопках і вміст вкладених сумок. Без рюкзака повертається порожній Array.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
