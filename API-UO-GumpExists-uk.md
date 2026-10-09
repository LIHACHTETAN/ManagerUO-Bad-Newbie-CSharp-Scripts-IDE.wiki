# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.

## Точний синтаксис

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Параметри

- `id` — Одноаргументна форма: числовий serial, GumpID чи індекс із 0. -1 тут не вибирає останній гамп.
- `firstId` — Двохаргументна форма: числовий 32-бітний serial, включаючи негативний Integer зі старшим бітом.
- `secondId` — Двоххаргументна форма: точний 32-бітний GumpID. 0 - точне число, не wildcard. Тільки -1 перемикає назад на одноаргументну перевірку firstId як serial/GumpID/індексу.

## Повертає

Integer - 1, якщо відповідне вікно існує зараз; 0 інакше. Не повертає індекс, serial чи кількість збігів.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Перевірка не вибирає вікно та не резервує його. Пара ID перевіряється повністю; ID зі старшим бітом не відключає фільтр.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. GumpExists

Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.

Зареєстровані форми:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GumpExists`.

#### 2. GumpExists

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Перевірка не вибирає вікно та не резервує його. Пара ID перевіряється повністю; ID зі старшим бітом не відключає фільтр.

Перевірений фрагмент C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GumpExists`.

#### 3. GumpExists

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Перевірка не вибирає вікно та не резервує його. Пара ID перевіряється повністю; ID зі старшим бітом не відключає фільтр.

Перевірений фрагмент C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GumpExists`.

Integer - 1, якщо відповідне вікно існує зараз; 0 інакше. Не повертає індекс, serial чи кількість збігів.


## Приклади

### Перевірити відомий ID

```vb
# Перевірити відомий ID
#
# Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.
#
# Integer - 1, якщо відповідне вікно існує зараз; 0 інакше. Чи не повертає індекс,
# serial або кількість збігів.

SUB Main()
    # 0x87654321 - шуканий GumpID або serial. Один аргумент не розрізняє ці простори ID.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Пояснення параметрів і виконання:**

- 0x87654321 - шуканий GumpID або serial. Один аргумент не розрізняє ці простори ID.

### Перевірити точну пару

```vb
# Перевірити точну пару
#
# Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.
#
# Integer - 1, якщо відповідне вікно існує зараз; 0 інакше. Чи не повертає індекс,
# serial або кількість збігів.

SUB Main()
    # Перше число - serial, друге - GumpID. Обидва негативні у знаковому Integer, але порівняння
    # зберігає всі 32 біта.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перше число - serial, друге - GumpID. Обидва негативні у знаковому Integer, але порівняння зберігає всі біти 32.

### Перевірити збережені ідентифікатори

```vb
# Перевірити збережені ідентифікатори
#
# Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.
#
# Integer - 1, якщо відповідне вікно існує зараз; 0 інакше. Чи не повертає індекс,
# serial або кількість збігів.

SUB Main()
    # info[0]/info[1] належать одному знімку. exists=1 означає наявність пари зараз; повторно
    # відкрите вікно з тією самою парою не відрізняється від колишнього.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- info[0]/info[1] належать одному знімку. exists=1 означає наявність пари зараз; повторно відкрите вікно з тією самою парою не відрізняється від попереднього.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
