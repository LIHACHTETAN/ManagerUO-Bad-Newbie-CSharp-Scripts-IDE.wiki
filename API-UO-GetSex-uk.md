# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає код статі та раси з моделі клієнта.

## Точний синтаксис

```text
UO.GetSex() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це не простий Boolean female.

## Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. RegisterCharacterGetterAliases

Читає код статі та раси з моделі клієнта. Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами. Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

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

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCharacterGetterAliases`.

#### 2. Invoke

Читає код статі та раси з моделі клієнта. Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це не простий Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Invoke`.

Підсумок зовнішньої команди: Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це не простий Boolean female.


## Приклади

### Вивести поточне значення свого персонажа

```vb
# Вивести поточне значення свого персонажа
#
# Читає код статі та раси з моделі клієнта.
#
# Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це
# не простий Boolean female.

SUB Main()
    # Виклик без аргументів відноситься до self. Код статі та раси зберігається в value.
    # STR перетворює число для виведення і змінює сенс результату.

    # Виклик без аргументів відноситься до self. Код статі та раси зберігається в value.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
END SUB
```

**Пояснення параметрів і виконання:**

- Виклик без аргументів відноситься до self. Код статі та раси зберігається в value.
- STR перетворює число для виведення і змінює сенс результату.

### Використовувати значення у прикладній перевірці

```vb
# Використовувати значення у прикладній перевірці
#
# Читає код статі та раси з моделі клієнта.
#
# Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це
# не простий Boolean female.

SUB Main()
    # Значення читається одного разу без аргументів. Код статі та раси використовується у наведеному
    # розрахунку або умові.
    # Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні
    # одиниці та обмеження, описані вище.

    # Значення читається одного разу без аргументів. Код статі та раси використовується у наведеному розрахунку або умові.
    VAR value = UO.GetSex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Значення читається одного разу без аргументів. Код статі та раси використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

### Спостерігати зміну за одну секунду

```vb
# Спостерігати зміну за одну секунду
#
# Читає код статі та раси з моделі клієнта.
#
# Integer - Сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Без персонажа також 0тому для наявності перевіряйте Exists(self). Це
# не простий Boolean female.

SUB Main()
    # Обидва дзвінки без аргументу читають своє поточне значення. WAIT(1000) дає паузу в
    # мілісекундах між знімками.
    # Порівнюється зміна: код статі та раси. Приклад нічого не змінює у світі і не чекає
    # нескінченно. Події всередині цієї секунди можуть бути пропущені.

    # Обидва дзвінки без аргументу читають своє поточне значення. WAIT(1000) дає паузу в мілісекундах між знімками.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. WAIT(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: код статі та раси. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
