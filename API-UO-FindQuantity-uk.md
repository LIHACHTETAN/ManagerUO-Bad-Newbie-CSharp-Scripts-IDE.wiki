# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає поточну кількість у першому результаті пошуку.

## Точний синтаксис

```text
UO.FindQuantity() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer — поточний Amount предмета з ID FindItem(); 1 для наявного персонажа, 0 для відсутнього/видаленого об’єкта. Інші стопки не додаються. Значення читається під час виклику.

## Поведінка

- Звичайний FindType з 1–5 аргументами, FindTypeEx і Count/CountEx/CountGround замінюють результати пошуку цього скрипту. Пошук без збігів очищує знімок. Зберігайте потрібні значення перед новим пошуком.
- Ці виклики не запускають пошук, не відкривають контейнери, не переміщують речі та не надсилають пакетів. Читаються завантажені клієнтом дані. FindCount(id) не потребує попереднього пошуку й не змінює його результати.
- FindItem/FindCount()/FindFullQuantity — знімок пошуку. FindQuantity та FindCount(id) читають поточну кількість: після пошуку предмет може змінитися чи зникнути.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає поточну кількість у першому результаті пошуку. У цій стадії викликаються `FindQuantity`. Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів нічого не винні змінювати цей знімок. Новий пошук без збігів обнулює FindItem, FindCount та FindFullQuantity та очищає GetFoundItems. Читання результату саме собою новий пошук не запускає.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

Метод `FindQuantity` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindQuantity`.

Підсумок зовнішньої команди: Integer — поточний предмет Amount з serial FindItem, 1 для існуючого персонажа, 0 для відсутнього/віддаленого об'єкта. Інші знайдені стоси не підсумовуються. На відміну від FindFullQuantity, кількість читається з поточного об'єкта під час виклику.


## Приклади

### Прочитати результат пошуку золота

```vb
# Прочитати результат пошуку золота
#
# Читає поточну кількість у першому результаті пошуку.
#
# Integer — поточний Amount предмета з ID FindItem(); 1 для наявного персонажа, 0 для
# відсутнього/видаленого об’єкта. Інші стопки не додаються. Значення читається під час виклику.

SUB Main()
    # type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий
    # вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

### Порівняти предмети, стопку й суму

```vb
# Порівняти предмети, стопку й суму
#
# Читає поточну кількість у першому результаті пошуку.
#
# Integer — поточний Amount предмета з ID FindItem(); 1 для наявного персонажа, 0 для
# відсутнього/видаленого об’єкта. Інші стопки не додаються. Значення читається під час виклику.

SUB Main()
    # Чотири читання стосуються одного пошуку. Дві стопки по 50: число об’єктів=2, перша стопка=50,
    # сума=100. FindItem — унікальний ID першої стопки, не її type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Пояснення параметрів і виконання:**

- Чотири читання стосуються одного пошуку. Дві стопки по 50: число об’єктів=2, перша стопка=50, сума=100. FindItem — унікальний ID першої стопки, не її type.

### Зберегти значення перед новим пошуком

```vb
# Зберегти значення перед новим пошуком
#
# Читає поточну кількість у першому результаті пошуку.
#
# Integer — поточний Amount предмета з ID FindItem(); 1 для наявного персонажа, 0 для
# відсутнього/видаленого об’єкта. Інші стопки не додаються. Значення читається під час виклику.

SUB Main()
    # Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved
    # зберігає попереднє значення; останній виклик читає новий результат.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindQuantity()))
END SUB
```

**Пояснення параметрів і виконання:**

- Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved зберігає попереднє значення; останній виклик читає новий результат.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
