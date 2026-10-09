# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає бітову маску Entity.Flags з відомого локального об'єкта.

## Точний синтаксис

```text
UO.GetFlags(id:Any) -> Integer
```

## Параметри

- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повертає

Integer - вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не логічний результат.

## Поведінка

- GetObject дозволяє посилання, потім bridge.World.Get читає Entity.Flags на ігровому потоці. Нульове значення може означати об'єкт без прапорів чи відсутність моделі; Exists відокремлює ці випадки. Команда не вимагає оновлення статусу.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetFlags

Читає бітову маску Entity.Flags з відомого локального об'єкта. У цій стадії викликаються `GetFlags`. GetObject дозволяє посилання, потім bridge.World.Get читає Entity.Flags на ігровому потоці. Нульове значення може означати об'єкт без прапорів чи відсутність моделі; Exists відокремлює ці випадки. Команда не вимагає оновлення статусу.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetFlags`.

#### 2. GetFlags

Метод `GetFlags` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetFlags`.

Підсумок зовнішньої команди: Integer – вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не логічний результат.


## Приклади

### Прапори себе

```vb
# Прапори себе
#
# Читає бітову маску Entity.Flags з відомого локального об'єкта.
#
# Integer - вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не
# логічний результат.

SUB Main()
    # Виводиться маска поточного персонажа.

    # Виводиться маска поточного персонажа.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Пояснення параметрів і виконання:**

- Виводиться маска поточного персонажа.

### Прапори відомої мети

```vb
# Прапори відомої мети
#
# Читає бітову маску Entity.Flags з відомого локального об'єкта.
#
# Integer - вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не
# логічний результат.

SUB Main()
    # Перевірка Exists відрізняється відсутньою моделлю.

    # Перевірка Exists відрізняється відсутньою моделлю.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка Exists відрізняється відсутньою моделлю.

### Відсутній serial

```vb
# Відсутній serial
#
# Читає бітову маску Entity.Flags з відомого локального об'єкта.
#
# Integer - вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не
# логічний результат.

SUB Main()
    # Нульовий serial звичайно відповідає Entity і повертає 0.

    # Нульовий serial звичайно відповідає Entity і повертає 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Пояснення параметрів і виконання:**

- Нульовий serial звичайно відповідає Entity і повертає 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
