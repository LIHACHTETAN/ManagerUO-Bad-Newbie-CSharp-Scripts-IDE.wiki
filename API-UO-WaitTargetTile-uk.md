# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує координатну ціль із необов'язковою графікою тайлу.

## Точний синтаксис

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Параметри

- `selector` — Тільки у формі з одним аргументом: рядок "lasttile", що повторює збережену точку.
- `type` — Graphic/type тайла, 0..65535, не serial. Нуль позначає координатну мету без зазначеної графіки. Є у формі з чотирма аргументами; у формі x/y/z дорівнює 0.
- `X` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `Y` — Світова координата Y на поточній карті, 0..65535.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `Z` — Висота ігрової точки для мережевого target використовуйте -128..127. Це не поверх і не шар екіпірування.
- `z` — Висота ігрової точки для мережевого target використовуйте -128..127. Це не поверх і не шар екіпірування.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

## Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitTargetTile

Готує координатну ціль із необов'язковою графікою тайлу.

Зареєстровані форми:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetTile`.

#### 2. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера не споживають.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetTile`.

#### 3. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetTile`.

#### 4. LastTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `LastTile`.

#### 5. CancelNextTarget

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CancelNextTarget`.

#### 6. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetTile`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.


## Приклади

### Координати без graphic

```vb
# Координати без graphic
#
# Готує координатну ціль із необов'язковою графікою тайлу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # x=1445, y=1690, z=0; відсутній type дорівнює 0.
    # Це точка світу. Команда не переміщає персонажа та не кладе предмет у гамп.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Пояснення параметрів і виконання:**

- x=1445, y=1690, z=0; відсутній type дорівнює 0.
- Це точка світу. Команда не переміщає персонажа та не кладе предмет у гамп.

### Явно вказати graphic тайла

```vb
# Явно вказати graphic тайла
#
# Готує координатну ціль із необов'язковою графікою тайлу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # type = 0x0CCA - приклад графіки; Використовуйте реальний type вибраного тайла. x/y/z - його світова
    # позиція.
    # Graphic та координати повинні описувати потрібний об'єкт картки; сервер перевіряє допустимість цілі.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Пояснення параметрів і виконання:**

- type = 0x0CCA - приклад графіки; Використовуйте реальний type вибраного тайла. x/y/z – його світова позиція.
- Graphic та координати повинні описувати потрібний об'єкт картки; сервер перевіряє допустимість цілі.

### Повторити збережену точку останнього target

```vb
# Повторити збережену точку останнього target
#
# Готує координатну ціль із необов'язковою графікою тайлу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # selector допускає лише рядок lasttile без урахування регістру. Інший рядок або число в
    # одноаргументної форми викликають помилку.
    # Використовуються останні поля тайлу у TargetManager. До першого вибору вони можуть бути нульовими:
    # спочатку виберіть потрібну точку у грі. Три чи чотири аргументи дозволяють задати її явно.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Пояснення параметрів і виконання:**

- selector допускає лише рядок lasttile без урахування регістру. Інший рядок чи число одноаргументної формі викликають помилку.
- Використовуються останні поля тайлу у TargetManager. До першого вибору вони можуть бути нульовими: спочатку оберіть потрібну точку в грі. Три чи чотири аргументи дозволяють задати її явно.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
