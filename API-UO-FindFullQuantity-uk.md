# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає загальну кількість одиниць, збережену останнім пошуком.

## Точний синтаксис

```text
UO.FindFullQuantity() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer — сума max(1, Amount) знайдених предметів, плюс 1 за кожного знайденого персонажа. Без збігів — 0. Дві стопки по 50 дають 100, а FindCount() — 2. Сума зберігається на момент пошуку.

## Поведінка

- Звичайний FindType з 1–5 аргументами, FindTypeEx і Count/CountEx/CountGround замінюють результати пошуку цього скрипту. Пошук без збігів очищує знімок. Зберігайте потрібні значення перед новим пошуком.
- Ці виклики не запускають пошук, не відкривають контейнери, не переміщують речі та не надсилають пакетів. Читаються завантажені клієнтом дані. FindCount(id) не потребує попереднього пошуку й не змінює його результати.
- FindItem/FindCount()/FindFullQuantity — знімок пошуку. FindQuantity та FindCount(id) читають поточну кількість: після пошуку предмет може змінитися чи зникнути.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає загальну кількість одиниць у знімку останнього пошуку. У цій стадії викликаються `FindFullQuantity`. Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів нічого не винні змінювати цей знімок. Новий пошук без збігів обнулює FindItem, FindCount та FindFullQuantity та очищає GetFoundItems. Читання результату саме собою новий пошук не запускає.

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

Метод `FindFullQuantity` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindFullQuantity`.

Підсумок зовнішньої команди: Integer - сума max(1, Amount) знайдених предметів; кожен знайдений персонаж додає 1. 0 без збігів. Дві стоси по 50 дають 100, а FindCount дасть 2. Це знімок на момент пошуку, не завжди оновлювана сума.


## Приклади

### Прочитати результат пошуку золота

```vb
# Прочитати результат пошуку золота
#
# Читає загальну кількість одиниць, збережену останнім пошуком.
#
# Integer — сума max(1, Amount) знайдених предметів, плюс 1 за кожного знайденого персонажа. Без
# збігів — 0. Дві стопки по 50 дають 100, а FindCount() — 2. Сума зберігається на момент пошуку.

SUB Main()
    # type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий
    # вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- type=0x0EED — золото, color=-1 — будь-який колір; backpack у цій формі FindType означає прямий вміст рюкзака. value зберігає результат обраної команди; STR показує його текстом.

### Порівняти предмети, стопку й суму

```vb
# Порівняти предмети, стопку й суму
#
# Читає загальну кількість одиниць, збережену останнім пошуком.
#
# Integer — сума max(1, Amount) знайдених предметів, плюс 1 за кожного знайденого персонажа. Без
# збігів — 0. Дві стопки по 50 дають 100, а FindCount() — 2. Сума зберігається на момент пошуку.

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
# Читає загальну кількість одиниць, збережену останнім пошуком.
#
# Integer — сума max(1, Amount) знайдених предметів, плюс 1 за кожного знайденого персонажа. Без
# збігів — 0. Дві стопки по 50 дають 100, а FindCount() — 2. Сума зберігається на момент пошуку.

SUB Main()
    # Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved
    # зберігає попереднє значення; останній виклик читає новий результат.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindFullQuantity()))
END SUB
```

**Пояснення параметрів і виконання:**

- Перший type — золото, 0x0F7A — інший тип реагенту. Другий FindType замінює знімок. saved зберігає попереднє значення; останній виклик читає новий результат.

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
