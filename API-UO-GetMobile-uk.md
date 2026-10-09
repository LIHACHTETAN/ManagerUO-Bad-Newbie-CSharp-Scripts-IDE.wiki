# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Збір компактного запису властивостей по одному ID.

## Точний синтаксис

```text
UO.GetMobile(ID:Any) -> Any
```

## Параметри

- `ID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повертає

Array з 9 полів: [0] Integer serial, [1] String ім'я, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer напрямок 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє, недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Наявність дев'яти полів не підтверджує існування персонажа; Використовуйте Exists. Команда сама не перевіряє, що ID належить саме Mobile. Для предмета можуть повернутися його ім'я/координати та нульові властивості персонажа.
- HP/MaxHP іншого персонажа залежить від надісланої сервером шкали. Z – висота, не шар екіпірування.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Збір компактного запису властивостей по одному ID. У цій стадії викликаються `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir`. Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера. Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial). Наявність дев'яти полів не підтверджує існування персонажа; Використовуйте Exists. Команда сама не перевіряє, що ID належить саме Mobile. Для предмета можуть повернутися його ім'я/координати та нульові властивості персонажа. HP/MaxHP іншого персонажа залежить від надісланої сервером шкали. Z – висота, не шар екіпірування.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetName`.

#### 3. GetX

Метод `GetX` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 4. GetY

Метод `GetY` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 5. GetZ

Метод `GetZ` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetZ`.

#### 6. GetHP

Метод `GetHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetHP`.

#### 7. GetMaxHP

Метод `GetMaxHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetMaxHP`.

#### 8. GetNotoriety

Метод `GetNotoriety` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetNotoriety`.

#### 9. GetDir

Метод `GetDir` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetDir`.

Підсумок зовнішньої команди: Array з 9 полів: [0] Integer serial, [1] String ім'я, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer напрямок 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє, недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.


## Приклади

### Прочитати ім'я та здоров'я свого персонажа

```vb
# Прочитати ім'я та здоров'я свого персонажа
#
# Збір компактного запису властивостей по одному ID.
#
# Array з 9 полів: [0] Integer serial, [1] String ім'я, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer напрямок
# 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє,
# недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

SUB Main()
    # ID=self. [1] – ім'я, [5]/[6] – поточні та максимальні HP, а не Mana.
    # Масив має фіксовані дев'ять полів. Порожнє ім'я та 0/0 можливі до входу у світ.

    # ID=self. [1] – ім'я, [5]/[6] – поточні та максимальні HP, а не Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Пояснення параметрів і виконання:**

- ID=self. [1] – ім'я, [5]/[6] – поточні та максимальні HP, а не Mana.
- Масив має фіксовані дев'ять полів. Порожнє ім'я та 0/0 можливі до входу у світ.

### Прочитати координати обраного персонажа

```vb
# Прочитати координати обраного персонажа
#
# Збір компактного запису властивостей по одному ID.
#
# Array з 9 полів: [0] Integer serial, [1] String ім'я, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer напрямок
# 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє,
# недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

SUB Main()
    # lasttarget повинен вказувати на персонажа. [2]/[3]/[4] — X/Y/Z світу.
    # Спочатку перевіряється наявність об'єкта. Якщо target є предметом у сумці, координати
    # відносяться до його гампа.

    # lasttarget повинен вказувати на персонажа. [2]/[3]/[4] — X/Y/Z світу.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- lasttarget повинен вказувати на персонажа. [2]/[3]/[4] — X/Y/Z світу.
- Спочатку перевіряється наявність об'єкта. Якщо target є предметом у сумці, координати відносяться до його гампа.

### Перевірити стан вибраного Mobile

```vb
# Перевірити стан вибраного Mobile
#
# Збір компактного запису властивостей по одному ID.
#
# Array з 9 полів: [0] Integer serial, [1] String ім'я, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer напрямок
# 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє,
# недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

SUB Main()
    # [7] – значення notoriety, [8] – напрямок 0..7. Жодне поле не є type.
    # Команда читає відомі дані, не спрямовує персонажа і не перемикає бойовий режим.

    # [7] – значення notoriety, [8] – напрямок 0..7. Жодне поле не є type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- [7] – значення notoriety, [8] – напрямок 0..7. Жодне поле не є type.
- Команда читає відомі дані, не спрямовує персонажа і не перемикає бойовий режим.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
