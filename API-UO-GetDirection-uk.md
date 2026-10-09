# UO.GetDirection

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає напрямок персонажа з моделі клієнта.

## Точний синтаксис

```text
UO.GetDirection() -> Integer
UO.GetDirection(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Необов'язковий об'єкт лише у зазначених однопараметричних формах: serial числом/hex-рядком, "self", "lasttarget" або ім'я AddObject. Це не graphic/type. Без аргументу читається свій персонаж. Перед читанням іншого об'єкта перевіряйте UO.Exists; невідоме ім'я не відкриває прицілу.

## Повертає

Integer - Напрям mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.

## Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. RegisterCharacterGetterAliases

Читає напрямок персонажа з моделі клієнта. Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами. Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetDir`.

```csharp
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 3. GetDir

Метод `GetDir` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetDir`.

Підсумок зовнішньої команди: Integer - Напрям mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.


## Приклади

### Вивести поточне значення свого персонажа

```vb
# Вивести поточне значення свого персонажа
#
# Читає напрямок персонажа з моделі клієнта.
#
# Integer - Напрям mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для
# невідомого mobile повертається 0, що також означає північ.

SUB Main()
    # Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
    # STR перетворює число для виведення і змінює сенс результату.

    # Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
    VAR value = UO.GetDirection()
    UO.Print('GetDirection: ' + STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
- STR перетворює число для виведення і змінює сенс результату.

### Використовувати значення у прикладній перевірці

```vb
# Використовувати значення у прикладній перевірці
#
# Читає напрямок персонажа з моделі клієнта.
#
# Integer - Напрям mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для
# невідомого mobile повертається 0, що також означає північ.

SUB Main()
    # Значення читається одного разу без аргументів. Напрямок персонажа використовується у
    # наведеному розрахунку або умові.
    # Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні
    # одиниці та обмеження, описані вище.

    # Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
    VAR value = UO.GetDirection()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

### Прочитати властивість вибраного об'єкта

```vb
# Прочитати властивість вибраного об'єкта
#
# Читає напрямок персонажа з моделі клієнта.
#
# Integer - Напрям mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для
# невідомого mobile повертається 0, що також означає північ.

SUB Main()
    # Єдиний аргумент вибирає об'єкт lasttarget; його serial повинен бути відомий клієнту.
    # Graphic/type сюди не передається.
    # Дані іншого об'єкта можуть бути невідомі навіть за позитивного Exists. Для координат предмета
    # у сумці виходить позиція контейнера, а чи не точка світу.

    # Єдиний аргумент вибирає об'єкт lasttarget; його serial повинен бути відомий клієнту. Graphic/type сюди не передається.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDirection('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Єдиний аргумент вибирає об'єкт lasttarget; його serial повинен бути відомий клієнту. Graphic/type сюди не передається.
- Дані іншого об'єкта можуть бути невідомі навіть за позитивного Exists. Для координат предмета у сумці виходить позиція контейнера, а чи не точка світу.

---

[ru](API-UO-GetDirection) · [en](API-UO-GetDirection-en) · [uk](API-UO-GetDirection-uk) · [de](API-UO-GetDirection-de) · [fr](API-UO-GetDirection-fr) · [it](API-UO-GetDirection-it) · [es](API-UO-GetDirection-es) · [zh-tw](API-UO-GetDirection-zh-tw) · [ja](API-UO-GetDirection-ja) · [ko](API-UO-GetDirection-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
