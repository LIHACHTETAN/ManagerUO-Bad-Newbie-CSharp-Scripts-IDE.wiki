# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Чекає на появу активного курсора мети в межах тайм-ауту.

## Точний синтаксис

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Параметри

- `MaxWaitTimeMS` — Максимальне очікування у мілісекундах. Нуль та негативні значення дають одну негайну перевірку; це не нескінченне очікування.

## Повертає

Integer 1 - курсор був активний під час перевірки; 0 – тайм-аут без курсору. Локальний callback-приціл також задовольняє цю перевірку. Це не є підтвердженням застосування підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Перевірка виконується з паузами до 25 мс у потоці скрипту і може бути перервана зупинкою.
- Сам метод не створює приціл і вибирає мету.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Чекає на появу активного курсора мети в межах тайм-ауту.

Зареєстровані форми:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

Перевірка виконується з паузами до 25 мс у потоці скрипту і може бути перервана зупинкою.

Перевірений фрагмент C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Сам метод не створює приціл і вибирає мету.

Перевірений фрагмент C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitUntilTargeting`.

Integer 1 - курсор був активний під час перевірки; 0 – тайм-аут без курсору. Локальний callback-приціл також задовольняє цю перевірку. Це не є підтвердженням застосування підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.


## Приклади

### Чекати на приціл навички

```vb
# Чекати на приціл навички
#
# Чекає на появу активного курсора мети в межах тайм-ауту.
#
# Integer 1 - курсор був активний під час перевірки; 0 – тайм-аут без курсору. Локальний
# callback-приціл також задовольняє цю перевірку. Це не підтвердження застосування
# підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

SUB Main()
    # MaxWaitTimeMS=3000, потім вибирається self.
    # WaitTargetSelf наперед не ставиться: цей приклад відповідає очевидно.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- MaxWaitTimeMS=3000, потім вибирається self.
- WaitTargetSelf наперед не ставиться: цей приклад відповідає очевидно.

### Одна перевірка

```vb
# Одна перевірка
#
# Чекає на появу активного курсора мети в межах тайм-ауту.
#
# Integer 1 - курсор був активний під час перевірки; 0 – тайм-аут без курсору. Локальний
# callback-приціл також задовольняє цю перевірку. Це не підтвердження застосування
# підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 або 0; ніякої тривалої паузи немає.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Пояснення параметрів і виконання:**

- MaxWaitTimeMS=0.
- ready - 1 або 0; ніякої тривалої паузи немає.

### Обробити тайм-аут

```vb
# Обробити тайм-аут
#
# Чекає на появу активного курсора мети в межах тайм-ауту.
#
# Integer 1 - курсор був активний під час перевірки; 0 – тайм-аут без курсору. Локальний
# callback-приціл також задовольняє цю перевірку. Це не підтвердження застосування
# підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

SUB Main()
    # 500 – половина секунди.
    # Відсутність прицілу може означати відмову дії або її автоматичну обробку: звіряйте
    # ігровий журнал.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 500 – половина секунди.
- Відсутність прицілу може означати відмову дії або її автоматичну обробку: звіряйте ігровий журнал.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
