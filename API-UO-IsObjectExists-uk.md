# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє наявність невіддаленого об'єкта у локальному світі клієнта.

## Точний синтаксис

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє.

## Повертає

Integer 1 - serial зараз дозволяється в завантажений предмет або mobile. Integer 0 - об'єкт невідомий клієнту, видалений або аліас не встановлений. Це не відповідь сервера про існування об'єкта: предмет поза видимою областю може існувати на сервері і давати 0 тут.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє наявність невіддаленого об'єкта у локальному світі клієнта.

Зареєстровані форми:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Exists

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Exists`.

Integer 1 - serial зараз дозволяється в завантажений предмет або mobile. Integer 0 - об'єкт невідомий клієнту, видалений або аліас не встановлений. Це не відповідь сервера про існування об'єкта: предмет поза видимою областю може існувати на сервері і давати 0 тут.


## Приклади

### Перевірити, чи доступний рюкзак

```vb
# Перевірити, чи доступний рюкзак
#
# Перевіряє наявність невіддаленого об'єкта у локальному світі клієнта.
#
# Integer 1 - serial зараз дозволяється в завантажений предмет або mobile. Integer 0 - об'єкт
# невідомий клієнту, вилучений чи аліас встановлено. Це не відповідь сервера про існування
# об'єкт: предмет поза видимої області може існувати на сервері і давати тут 0.

SUB Main()
    # Аргумент backpack - аліас serial рюкзака власного персонажа.
    # 1 не означає, що вміст рюкзака вже повністю отриманий або відкритий.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент backpack - аліас serial рюкзака власного персонажа.
- 1 не означає, що вміст рюкзака вже повністю отриманий або відкритий.

### Повторно перевірити збережений serial

```vb
# Повторно перевірити збережений serial
#
# Перевіряє наявність невіддаленого об'єкта у локальному світі клієнта.
#
# Integer 1 - serial зараз дозволяється в завантажений предмет або mobile. Integer 0 - об'єкт
# невідомий клієнту, вилучений чи аліас встановлено. Це не відповідь сервера про існування
# об'єкт: предмет поза видимої області може існувати на сервері і давати тут 0.

SUB Main()
    # target зберігає певний serial. Нове значення lasttarget не замінить його.
    # Після паузи 500 мс об'єкт міг залишити видимість, тому перевірка виконується заново.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- target зберігає певний serial. Нове значення lasttarget не замінить його.
- Після паузи 500 мс об'єкт міг залишити видимість, тому перевірка виконується заново.

### Відрізнити форматування ID від наявності об'єкта

```vb
# Відрізнити форматування ID від наявності об'єкта
#
# Перевіряє наявність невіддаленого об'єкта у локальному світі клієнта.
#
# Integer 1 - serial зараз дозволяється в завантажений предмет або mobile. Integer 0 - об'єкт
# невідомий клієнту, вилучений чи аліас встановлено. Це не відповідь сервера про існування
# об'єкт: предмет поза видимої області може існувати на сервері і давати тут 0.

SUB Main()
    # GetSerial форматує число 1073746484 як 0x40001234, навіть якщо об'єкта немає.
    # Тільки наступна перевірка повідомляє про наявність цього serial у поточному локальному світі.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Пояснення параметрів і виконання:**

- GetSerial форматує число 1073746484 як 0x40001234, навіть якщо об'єкта немає.
- Тільки наступна перевірка повідомляє про наявність цього serial у поточному локальному світі.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
