# UO.IsParalysed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає відомий клієнту прапорець паралічу персонажа.

## Точний синтаксис

```text
UO.IsParalysed() -> Integer
UO.IsParalysed(value:Any) -> Integer
```

## Параметри

- `value` — Необов’язковий serial/ID mobile: число, hex-рядок, self, lasttarget, інше стандартне ім’я об’єкта або ім’я AddObject. Це не graphic/type. Без аргументу вибирається self. Невідоме ім’я дає 0; курсор вибору не відкривається.

## Повертає

Integer Boolean: 1 = TRUE — завантажений mobile має прапорець IsParalyzed; 0 = FALSE — прапорця немає, mobile невідомий, видалений або об’єкт є предметом. Це не тривалість паралічу; 0 не гарантує можливість рухатися.

## Поведінка

- Використовуйте Paralyzed для перевірки прапорця паралічу. Варіанти Is/Get, GetParalisa, Frozen та GetLocked читають той самий прапорець.
- Команда лише читає локальні дані. Вона не накладає і не знімає параліч, не чекає його завершення та не запитує оновлення сервера.
- Для цієї перевірки value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Це прапорець, а не кількість або ID.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. RegisterCharacterGetterAliases

Перевіряє відомий клієнт прапор паралічу персонажа.

Зареєстровані форми:
```text
UO.IsParalysed() -> Integer
UO.IsParalysed(value:Any) -> Integer
```

Використовуйте Paralyzed для перевірки прапора паралічу. Варіанти Is/Get, GetParalisa, Frozen та GetLocked читають той самий прапор.

Перевірений фрагмент C#:
```csharp
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
            AddInteger(() => bridge.IsMoving(), "Moving", "IsMoving");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RegisterCharacterGetterAliases`.

#### 2. Dead

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Команда лише читає локальні дані. Вона не накладає і не знімає параліч, не чекає його закінчення і не надсилає запит на оновлення серверу.

Перевірений фрагмент C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Dead`.

#### 3. IsDead

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsDead`.

#### 4. GetHP

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetHP`.

#### 5. GetMaxHP

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetMaxHP`.

#### 6. GetX

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 7. GetY

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 8. GetZ

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetZ`.

#### 9. GetDir

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetDir`.

#### 10. GetNotoriety

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetNotoriety`.

#### 11. Exists

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Exists`.

#### 12. Hidden

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Hidden`.

#### 13. Poisoned

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Poisoned`.

#### 14. GetLocked

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLocked`.

#### 15. Flying

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Flying`.

#### 16. IsMoving

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsMoving`.

#### 17. IsOnline

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsOnline`.

#### 18. GetName

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для результату цієї перевірки умови value = TRUE, value = 1 та IF value рівнозначні. TRUE/FALSE пишуться без лапок. Значення зберігає значення прапора, а не кількість або ID.

Перевірений фрагмент C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetName`.

Integer Boolean: 1 = TRUE - завантажений mobile має прапор IsParalyzed; 0 = FALSE - прапора немає, mobile невідомий, віддалений або об'єкт є предметом. Це не час паралічу та не гарантія можливості руху при результаті 0.


## Приклади

### Перевірити себе через TRUE

```vb
# Перевірити себе через TRUE
#
# Читає відомий клієнту прапорець паралічу персонажа.
#
# Integer Boolean: 1 = TRUE — завантажений mobile має прапорець IsParalyzed; 0 = FALSE —
# прапорця немає, mobile невідомий, видалений або об’єкт є предметом. Це не тривалість паралічу;
# 0 не гарантує можливість рухатися.

SUB Main()
    # Порожні дужки вибирають self. state зберігає один знімок прапорця; TRUE — числова константа 1.
    # FALSE не виключає стіну, брак витривалості чи іншу причину зупинки.

    VAR state = UO.IsParalysed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожні дужки вибирають self. state зберігає один знімок прапорця; TRUE — числова константа 1.
- FALSE не виключає стіну, брак витривалості чи іншу причину зупинки.

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Читає відомий клієнту прапорець паралічу персонажа.
#
# Integer Boolean: 1 = TRUE — завантажений mobile має прапорець IsParalyzed; 0 = FALSE —
# прапорця немає, mobile невідомий, видалений або об’єкт є предметом. Це не тривалість паралічу;
# 0 не гарантує можливість рухатися.

SUB Main()
    # target зберігає serial останньої цілі як hex-рядок. IsNpc перевіряє завантаженого mobile,
    # зокрема гравця.
    # Аргумент вибирає саме збережений target. Новий курсор не відкривається, lasttarget не
    # змінюється.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalysed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- target зберігає serial останньої цілі як hex-рядок. IsNpc перевіряє завантаженого mobile, зокрема гравця.
- Аргумент вибирає саме збережений target. Новий курсор не відкривається, lasttarget не змінюється.

### Обмежено чекати зняття паралічу

```vb
# Обмежено чекати зняття паралічу
#
# Читає відомий клієнту прапорець паралічу персонажа.
#
# Integer Boolean: 1 = TRUE — завантажений mobile має прапорець IsParalyzed; 0 = FALSE —
# прапорця немає, mobile невідомий, видалений або об’єкт є предметом. Це не тривалість паралічу;
# 0 не гарантує можливість рухатися.

SUB Main()
    # Не більше десяти пауз по 100 мс. Кожен виклик без аргументу повторно читає self.
    # Після циклу окремо перевіряється наявність self. Це спостереження приблизно одну секунду плюс
    # виконання команд, а не гарантоване одужання.

    VAR attempts = 0
    WHILE UO.IsParalysed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalysed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Не більше десяти пауз по 100 мс. Кожен виклик без аргументу повторно читає self.
- Після циклу окремо перевіряється наявність self. Це спостереження приблизно одну секунду плюс виконання команд, а не гарантоване одужання.

---

[ru](API-UO-IsParalysed) · [en](API-UO-IsParalysed-en) · [uk](API-UO-IsParalysed-uk) · [de](API-UO-IsParalysed-de) · [fr](API-UO-IsParalysed-fr) · [it](API-UO-IsParalysed-it) · [es](API-UO-IsParalysed-es) · [zh-tw](API-UO-IsParalysed-zh-tw) · [ja](API-UO-IsParalysed-ja) · [ko](API-UO-IsParalysed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
