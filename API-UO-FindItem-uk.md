# UO.FindItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає serial першого об’єкта останнього пошуку.

## Точний синтаксис

```text
UO.FindItem() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer — serial/ID першого об’єкта або 0 без результату. Це не graphic/type. На відміну від FindType, повертається число, а не hex-рядок.

## Поведінка

- Звичайний FindType з 1–5 аргументами, FindTypeEx і Count/CountEx/CountGround замінюють результати пошуку цього скрипту. Пошук без збігів очищує знімок. Зберігайте потрібні значення перед новим пошуком.
- Ці виклики не запускають пошук, не відкривають контейнери, не переміщують речі та не надсилають пакетів. Читаються завантажені клієнтом дані. FindCount(id) не потребує попереднього пошуку й не змінює його результати.
- FindItem/FindCount()/FindFullQuantity — знімок пошуку. FindQuantity та FindCount(id) читають поточну кількість: після пошуку предмет може змінитися чи зникнути.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає перший результат останнього звичайного пошуку serial. Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів нічого не винні змінювати цей знімок. Новий пошук без збігів обнулює FindItem, FindCount та FindFullQuantity та очищає GetFoundItems. Читання результату саме собою новий пошук не запускає.

```csharp
case "finditem": return new InjectionValue(bridge.FindItem);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди: Integer - serial/ID першого знайденого об'єкта, 0 за відсутності результату. Це числовий serial, тоді як FindType повертає hex-рядок або порожній рядок. Чи не повертає type.


## Приклади

### Прочитати результат пошуку золота

```vb
# Прочитати результат пошуку золота
#
# Читає serial першого об’єкта останнього пошуку.
#
# Integer — serial/ID першого об’єкта або 0 без результату. Це не graphic/type. На відміну від
# FindType, повертається число, а не hex-рядок.

SUB Main()
    # type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий
    # вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindItem()
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

### Порівняти предмети, стопку й суму

```vb
# Порівняти предмети, стопку й суму
#
# Читає serial першого об’єкта останнього пошуку.
#
# Integer — serial/ID першого об’єкта або 0 без результату. Це не graphic/type. На відміну від
# FindType, повертається число, а не hex-рядок.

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
# Читає serial першого об’єкта останнього пошуку.
#
# Integer — serial/ID першого об’єкта або 0 без результату. Це не graphic/type. На відміну від
# FindType, повертається число, а не hex-рядок.

SUB Main()
    # Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved
    # зберігає попереднє значення; останній виклик читає новий результат.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindItem()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindItem()))
END SUB
```

**Пояснення параметрів і виконання:**

- Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved зберігає попереднє значення; останній виклик читає новий результат.

---

[ru](API-UO-FindItem) · [en](API-UO-FindItem-en) · [uk](API-UO-FindItem-uk) · [de](API-UO-FindItem-de) · [fr](API-UO-FindItem-fr) · [it](API-UO-FindItem-it) · [es](API-UO-FindItem-es) · [zh-tw](API-UO-FindItem-zh-tw) · [ja](API-UO-FindItem-ja) · [ko](API-UO-FindItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
