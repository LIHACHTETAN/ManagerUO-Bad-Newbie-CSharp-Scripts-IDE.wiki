# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає репутацію персонажа із моделі клієнта.

## Точний синтаксис

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Параметри

- `id` — Необов'язковий об'єкт лише у зазначених однопараметричних формах: serial числом/hex-рядком, "self", "lasttarget" або ім'я AddObject. Це не graphic/type. Без аргументу читається свій персонаж. Перед читанням іншого об'єкта перевіряйте UO.Exists; невідоме ім'я не відкриває прицілу.
- `ObjID` — Необов'язковий об'єкт лише у зазначених однопараметричних формах: serial числом/hex-рядком, "self", "lasttarget" або ім'я AddObject. Це не graphic/type. Без аргументу читається свій персонаж. Перед читанням іншого об'єкта перевіряйте UO.Exists; невідоме ім'я не відкриває прицілу.

## Повертає

Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Це код стану, а не hue, karma або fame. Невідомий mobile дає 0.

## Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. RegisterCharacterGetterAliases

Читає репутацію персонажа із моделі клієнта. Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами. Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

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

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

Метод `GetNotoriety` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetNotoriety`.

#### 3. GetNotoriety

Метод `GetNotoriety` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetNotoriety`.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetNotoriety`.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

Метод `GetNotoriety` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetNotoriety`.

Підсумок зовнішньої команди: Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Це код стану, а не hue, karma або fame. Невідомий mobile дає 0.


## Приклади

### Вивести поточне значення свого персонажа

```vb
# Вивести поточне значення свого персонажа
#
# Читає репутацію персонажа із моделі клієнта.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Це код стану, а не hue, karma або fame. Невідомий mobile дає 0.

SUB Main()
    # Виклик без аргументів відноситься до self. Репутацію персонажа зберігається у value.
    # STR перетворює число для виведення і змінює сенс результату.

    # Виклик без аргументів відноситься до self. Репутацію персонажа зберігається у value.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Виклик без аргументів відноситься до self. Репутацію персонажа зберігається у value.
- STR перетворює число для виведення і змінює сенс результату.

### Використовувати значення у прикладній перевірці

```vb
# Використовувати значення у прикладній перевірці
#
# Читає репутацію персонажа із моделі клієнта.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Це код стану, а не hue, karma або fame. Невідомий mobile дає 0.

SUB Main()
    # Значення читається одного разу без аргументів. Репутацію персонажа використовується у
    # наведеному розрахунку або умові.
    # Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні
    # одиниці та обмеження, описані вище.

    # Значення читається одного разу без аргументів. Репутацію персонажа використовується у наведеному розрахунку або умові.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Значення читається одного разу без аргументів. Репутацію персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

### Прочитати властивість вибраного об'єкта

```vb
# Прочитати властивість вибраного об'єкта
#
# Читає репутацію персонажа із моделі клієнта.
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Це код стану, а не hue, karma або fame. Невідомий mobile дає 0.

SUB Main()
    # Єдиний аргумент вибирає об'єкт lasttarget; його serial повинен бути відомий клієнту.
    # Graphic/type сюди не передається.
    # Дані іншого об'єкта можуть бути невідомі навіть за позитивного Exists. Для координат предмета
    # у сумці виходить позиція контейнера, а чи не точка світу.

    # Єдиний аргумент вибирає об'єкт lasttarget; його serial повинен бути відомий клієнту. Graphic/type сюди не передається.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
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

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
