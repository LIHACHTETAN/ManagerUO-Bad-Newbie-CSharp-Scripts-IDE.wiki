# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає титул персонажа.

## Точний синтаксис

```text
UO.CharacterTitle() -> String
```

## Параметри

Параметрів немає.

## Повертає

String - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

## Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. RegisterCharacterGetterAliases

Читає титул персонажа. Читаються вже отримані локальні дані. Запит не відкриває status і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами. Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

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

void AddText(Func<string> getter, params string[] names)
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

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCharacterGetterAliases`.

#### 2. Invoke

Читає титул персонажа. String - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Invoke`.

Підсумок зовнішньої команди: String – відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.


## Приклади

### Показати текст після входу

```vb
# Показати текст після входу
#
# Читає титул персонажа.
#
# String - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або
# відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою
# IDE.

SUB Main()
    # Параметрів немає: читається self.
    # Порожній рядок опрацьовується явно; це не текст "0".

    # Параметрів немає: читається self.
    VAR text = UO.CharacterTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

### Додати текст до повідомлення журналу

```vb
# Додати текст до повідомлення журналу
#
# Читає титул персонажа.
#
# String - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або
# відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою
# IDE.

SUB Main()
    # Читається свій персонаж, значення зберігається рядком.
    # Оператор + з'єднує рядки; STR для цього результату не потрібний.

    # Читається свій персонаж, значення зберігається рядком.
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Пояснення параметрів і виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; STR для цього результату не потрібний.

### Порівняти два знімки

```vb
# Порівняти два знімки
#
# Читає титул персонажа.
#
# String - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або
# відсутність об'єкта. Це не serial і не шлях профілю. Ігрове ім'я/титул не перекладається мовою
# IDE.

SUB Main()
    # Обидва виклики належать до self; WAIT задає паузу 1000 мс.
    # Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

    # Обидва виклики належать до self; WAIT задає паузу 1000 мс.
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Обидва виклики належать до self; WAIT задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
