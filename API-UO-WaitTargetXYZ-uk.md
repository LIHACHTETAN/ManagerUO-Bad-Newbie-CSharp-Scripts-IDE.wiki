# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує координатну мету з graphic=0 для наступного серверного прицілу.

## Точний синтаксис

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## Параметри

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

#### 1. ExecuteClientApiCompatibility

Готує координатну мету з graphic=0 для наступного серверного прицілу.

Зареєстровані форми:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.

Перевірений фрагмент C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера не споживають.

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

#### 3. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetTile`.

#### 4. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetTile`.

#### 5. LastTile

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

#### 6. CancelNextTarget

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CancelNextTarget`.

#### 7. WaitTargetTile

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

Перевірений фрагмент C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetTile`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.


## Приклади

### Вказати точку світу

```vb
# Вказати точку світу
#
# Готує координатну мету з graphic=0 для наступного серверного прицілу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic дорівнює 0.
    # Відповідь буде надіслано з появою серверного координатного прицілу.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Пояснення параметрів і виконання:**

- X=1445, Y=1690, Z=0. Graphic дорівнює 0.
- Відповідь буде надіслано з появою серверного координатного прицілу.

### Використовувати точку під персонажем

```vb
# Використовувати точку під персонажем
#
# Готує координатну мету з graphic=0 для наступного серверного прицілу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # X/Y/Z зчитуються з власного персонажа.
    # Це координатна ціль, а не object target на serial персонажа. Для останнього потрібна
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**Пояснення параметрів і виконання:**

- X/Y/Z зчитуються з власного персонажа.
- Це координатна ціль, а не object target на serial персонажа. Для останнього потрібна WaitTargetSelf.

### Підготувати точку для інструменту

```vb
# Підготувати точку для інструменту
#
# Готує координатну мету з graphic=0 для наступного серверного прицілу.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # Координати замініть точкою видобутку. UseType шукає лопату type=0x0F39 будь-якого кольору в рюкзаку.
    # Якщо потрібного інструменту немає, приберіть підготовку через CancelWaitTarget, перш ніж
    # переходити до іншої дії.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**Пояснення параметрів і виконання:**

- Координати замініть точкою видобутку. UseType шукає лопату type=0x0F39 будь-якого кольору в рюкзаку.
- Якщо потрібного інструменту немає, приберіть підготовку через CancelWaitTarget, перш ніж переходити до іншої дії.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
