# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.

## Точний синтаксис

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## Параметри

- `ObjID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Click дозволяє посилання через ObjectChecked. ClickOnObject спочатку використовує Arg для serial і викликає Click(int). Це запит підпису/інформації об'єкта, а не DoubleClick і використання предмета. Серверна відповідь надходить асинхронно.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Відправляє одиночне клацання по об'єкту через GameActions.SingleClick. Click дозволяє посилання через ObjectChecked. ClickOnObject спочатку використовує Arg для serial і викликає Click(int). Це запит підпису/інформації об'єкта, а не DoubleClick і використання предмета. Серверна відповідь надходить асинхронно.

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Click

Метод `Click` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Click`.

#### 3. Click

Метод `Click` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Click`.

```csharp
public void Click(int id) => bridge.Click(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Click`.

#### 4. Click

Метод `Click` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Click`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Клацнути по персонажу

```vb
# Клацнути по персонажу
#
# Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Одиночне клацання відправляється self.

    # Одиночне клацання відправляється self.
    UO.ClickOnObject('self')
END SUB
```

**Пояснення параметрів і виконання:**

- Одиночне клацання відправляється self.

### Натиснути на останню мету

```vb
# Натиснути на останню мету
#
# Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перед відправкою перевіряється локальне існування цілі.

    # Перед відправкою перевіряється локальне існування цілі.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перед відправкою перевіряється локальне існування цілі.

### Натиснути на рюкзак

```vb
# Натиснути на рюкзак
#
# Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.

    # Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
