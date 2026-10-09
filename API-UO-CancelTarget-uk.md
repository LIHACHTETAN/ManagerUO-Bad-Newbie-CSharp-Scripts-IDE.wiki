# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скасує активний курсор та очищає підготовлені відповіді на приціл.

## Точний синтаксис

```text
UO.CancelTarget() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

## Поведінка

- Вже надіслані серверу відповіді не відгукуються.
- Локальний callback-приціл отримує скасування; для активного серверного прицілу відправляється скасування цілі.
- Черга загальна клієнта: її очищення належить до підготовленим відповідей всіх процедур.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. CancelTarget

Скасує активний курсор та очищає підготовлені відповіді на приціл. Гілки помилки викидають NativeSubrutineException: умови наведені у коді. Вже надіслані серверу відповіді не відгукуються. Локальний callback-приціл отримує скасування; для активного серверного прицілу відправляється скасування цілі. Черга загальна клієнта: її очищення належить до підготовленим відповідей всіх процедур.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CancelTarget`.

#### 2. CancelTarget

Метод `CancelTarget` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `GetWaitTargetQueue`, `IsTargeting`, `CancelTarget`.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CancelTarget`.

#### 3. GetWaitTargetQueue

Метод `GetWaitTargetQueue` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWaitTargetQueue`.

#### 4. IsTargeting

Метод `IsTargeting` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsTargeting`.

#### 5. CancelTarget

Метод `CancelTarget` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CancelTarget`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.


## Приклади

### Зняти підготовку

```vb
# Зняти підготовку
#
# Скасує активний курсор та очищає підготовлені відповіді на приціл.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # Аргументів немає.
    # Відкладена відповідь на self видаляється.

    # Аргументів немає.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає.
- Відкладена відповідь на self видаляється.

### Замінити раніше підготовлену точку

```vb
# Замінити раніше підготовлену точку
#
# Скасує активний курсор та очищає підготовлені відповіді на приціл.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # 1445/1690/0 – приклад нової точки світу.
    # Старі відповіді забираються до постановки нової мети.

    # 1445/1690/0 – приклад нової точки світу.
    UO.CancelTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Пояснення параметрів і виконання:**

- 1445/1690/0 – приклад нової точки світу.
- Старі відповіді забираються до постановки нової мети.

### Відмовитись після тайм-ауту

```vb
# Відмовитись після тайм-ауту
#
# Скасує активний курсор та очищає підготовлені відповіді на приціл.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # WAIT=1000 мс - обмеження цього прикладу.
    # Перевіряється черга, що залишилася, а не успішність навички. За відсутності серверного
    # прицілу, наступна стороння команда не отримає стару відповідь.

    # WAIT=1000 мс - обмеження цього прикладу.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- WAIT=1000 мс - обмеження цього прикладу.
- Перевіряється черга, що залишилася, а не успішність навички. За відсутності серверного прицілу, наступна стороння команда не отримає стару відповідь.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
