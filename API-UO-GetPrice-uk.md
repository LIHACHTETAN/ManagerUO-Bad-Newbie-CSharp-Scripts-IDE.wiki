# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає відому клієнту Item.Price для serial предмета.

## Точний синтаксис

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повертає

Integer - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; Ціни вище 2147483647 відображаються як негативне int.

## Поведінка

- Команда не просить пропозицію вендора. Значення залежить від раніше отриманих клієнтом даних. Нуль може означати невідому/нульову ціну чи відсутність предмета; Використовуйте Exists для перевірки об'єкта.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає відому клієнту Item.Price для serial предмета. У цій стадії викликаються `GetPrice`. Команда не просить пропозицію вендора. Значення залежить від раніше отриманих клієнтом даних. Нуль може означати невідому/нульову ціну чи відсутність предмета; Використовуйте Exists для перевірки об'єкта.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetPrice

Метод `GetPrice` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetPrice`.

Підсумок зовнішньої команди: Integer - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; Ціни вище 2147483647 відображаються як негативне int.


## Приклади

### Ціна вибраного предмета

```vb
# Ціна вибраного предмета
#
# Читає відому клієнту Item.Price для serial предмета.
#
# Integer - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; Ціни вище
# 2147483647 відображаються як негативне int.

SUB Main()
    # Результат є кешованим Item.Price.

    # Результат є кешованим Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Результат є кешованим Item.Price.

### Нульовий serial

```vb
# Нульовий serial
#
# Читає відому клієнту Item.Price для serial предмета.
#
# Integer - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; Ціни вище
# 2147483647 відображаються як негативне int.

SUB Main()
    # Відсутній предмет дає 0.

    # Відсутній предмет дає 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Пояснення параметрів і виконання:**

- Відсутній предмет дає 0.

### Знімок ціни

```vb
# Знімок ціни
#
# Читає відому клієнту Item.Price для serial предмета.
#
# Integer - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; Ціни вище
# 2147483647 відображаються як негативне int.

SUB Main()
    # Тільки новий виклик перечитує модель; пауза сама не просить ціни.

    # Тільки новий виклик перечитує модель; пауза сама не просить ціни.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Пояснення параметрів і виконання:**

- Тільки новий виклик перечитує модель; пауза сама не просить ціни.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
