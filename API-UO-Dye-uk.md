# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Використовує переданий предмет фарбування; при другому аргументі наперед ставить об'єктну wait-target.

## Точний синтаксис

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Параметри

- `dyeObject` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.
- `target` — Необов'язковий об'єкт/serial наступної мети. Без другого аргументу нову мету не ставлять.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Двоххаргументна форма спочатку викликає WaitTargetObject(target), потім UseObject(dyeObject). Форма з одним аргументом лише використовує предмет. Це відправлення дій; колір, право забарвлення та результат визначаються сервером.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Використовує переданий предмет фарбування; при другому аргументі наперед ставить об'єктну wait-target. У цій стадії викликаються `WaitTargetObject`, `UseObject`, `GetLastObject`. Двоххаргументна форма спочатку викликає WaitTargetObject(target), потім UseObject(dyeObject). Форма з одним аргументом лише використовує предмет. Це відправлення дій; колір, право забарвлення та результат визначаються сервером.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

Метод `WaitTargetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetObject`.

#### 3. WaitTargetObject

Метод `WaitTargetObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetObject`.

#### 4. UseObject

Метод `UseObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

#### 5. GetLastObject

Метод `GetLastObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastObject`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Використовувати предмет забарвлення

```vb
# Використовувати предмет забарвлення
#
# Використовує переданий предмет фарбування; при другому аргументі наперед ставить об'єктну
# wait-target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Одноаргументний виклик не ставить за мету.

    # Одноаргументний виклик не ставить за мету.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Одноаргументний виклик не ставить за мету.

### Пофарбувати обрану мету

```vb
# Пофарбувати обрану мету
#
# Використовує переданий предмет фарбування; при другому аргументі наперед ставить об'єктну
# wait-target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Target ставиться перед подвійним клацанням dye.

    # Target ставиться перед подвійним клацанням dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Target ставиться перед подвійним клацанням dye.

### Збережені імена

```vb
# Збережені імена
#
# Використовує переданий предмет фарбування; при другому аргументі наперед ставить об'єктну
# wait-target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Приклад використовує попередньо збережені імена dye та cloth.

    # Приклад використовує попередньо збережені імена dye та cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Приклад використовує попередньо збережені імена dye та cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
