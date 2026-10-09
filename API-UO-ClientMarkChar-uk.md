# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Оновлює клієнтські позначки LastTarget та/або LastAttack.

## Точний синтаксис

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Параметри

- `actionIndex` — Integer: 1 - LastTarget; 2 - LastAttack; 3 - обидві. Інші значення друкують помилку.
- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- ClientMarkChar змінює збережені цілі, не відправляючи атаку та не відповідаючи на серверний target. Наступні команди можуть використовувати нову позначку.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ClientMarkChar

Оновлює клієнтські позначки LastTarget та/або LastAttack. У цій стадії викликаються `ClientMarkChar`. ClientMarkChar змінює збережені цілі, не відправляючи атаку та не відповідаючи на серверний target. Наступні команди можуть використовувати нову позначку.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ClientMarkChar`.

#### 2. ClientMarkChar

Метод `ClientMarkChar` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClientMarkChar`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Оновити LastTarget

```vb
# Оновити LastTarget
#
# Оновлює клієнтські позначки LastTarget та/або LastAttack.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Збереженою метою стає свій персонаж.

    # Збереженою метою стає свій персонаж.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Пояснення параметрів і виконання:**

- Збереженою метою стає свій персонаж.

### Оновити обидві мітки

```vb
# Оновити обидві мітки
#
# Оновлює клієнтські позначки LastTarget та/або LastAttack.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Остання мета використовується для обох клієнтських позначок.

    # Остання мета використовується для обох клієнтських позначок.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Остання мета використовується для обох клієнтських позначок.

### Неправильна дія

```vb
# Неправильна дія
#
# Оновлює клієнтські позначки LastTarget та/або LastAttack.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нуль не входить до набору дій і призводить до повідомлення про помилку.

    # Нуль не входить до набору дій і призводить до повідомлення про помилку.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Пояснення параметрів і виконання:**

- Нуль не входить до набору дій і призводить до повідомлення про помилку.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
