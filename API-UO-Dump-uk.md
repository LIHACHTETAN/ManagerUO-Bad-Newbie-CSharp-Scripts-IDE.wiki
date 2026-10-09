# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує діагностичний знімок відомого клієнта об'єкта.

## Точний синтаксис

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Параметри

- `object` — Необов'язковий serial/посилання. Без аргументу використається bridge.LastTarget.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Повідомлення містить serial як 0xXXXXXXXX, ім'я, graphic/type, hue та X/Y/Z. Поля читаються із локальної моделі; відсутній об'єкт дає порожнє ім'я та нульові поля. Команда не просить нових server properties.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Друкує діагностичний знімок відомого клієнта об'єкта. У цій стадії викликаються `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ`. Повідомлення містить serial як 0xXXXXXXXX, ім'я, graphic/type, hue та X/Y/Z. Поля читаються із локальної моделі; відсутній об'єкт дає порожнє ім'я та нульові поля. Команда не просить нових server properties.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetName`.

#### 3. GetGraphics

Метод `GetGraphics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGraphics`.

#### 4. GetColor

Метод `GetColor` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetColor`.

#### 5. GetX

Метод `GetX` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 6. GetY

Метод `GetY` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 7. GetZ

Метод `GetZ` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetZ`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Знімок останньої мети

```vb
# Знімок останньої мети
#
# Друкує діагностичний знімок відомого клієнта об'єкта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Відсутній аргумент означає LastTarget.

    # Відсутній аргумент означає LastTarget.
    UO.Dump()
END SUB
```

**Пояснення параметрів і виконання:**

- Відсутній аргумент означає LastTarget.

### Знімок себе

```vb
# Знімок себе
#
# Друкує діагностичний знімок відомого клієнта об'єкта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Усі поля ставляться до свого персонажа.

    # Усі поля ставляться до свого персонажа.
    UO.Dump('self')
END SUB
```

**Пояснення параметрів і виконання:**

- Усі поля ставляться до свого персонажа.

### Знімок перевіреного об'єкту

```vb
# Знімок перевіреного об'єкту
#
# Друкує діагностичний знімок відомого клієнта об'єкта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перевірка Exists відокремлює відсутню модель від об'єкта з нульовими полями.

    # Перевірка Exists відокремлює відсутню модель від об'єкта з нульовими полями.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка Exists відокремлює відсутню модель від об'єкта з нульовими полями.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
