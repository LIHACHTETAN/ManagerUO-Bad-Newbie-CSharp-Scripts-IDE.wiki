# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє, чи залишилися підготовлені відповіді у черзі target.

## Точний синтаксис

```text
UO.IsWaitTargetActive() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer 1 - є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0 - черга порожня. Не наявність відкритого курсора; для курсору використовуйте TargetPresent/Targeting.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається черга всього клієнта. Якщо одночасно працюють кілька процедур, враховуються відповіді кожної з них.
- Нуль означає лише відсутність очікуваної відповіді. Він не підтверджує успішне застосування навички або заклинання на сервері.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє, чи залишилися підготовлені відповіді у черзі target.

Зареєстровані форми:
```text
UO.IsWaitTargetActive() -> Any
```

Читається черга всього клієнта. Якщо одночасно працюють кілька процедур, враховуються відповіді кожної з них.

Перевірений фрагмент C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Waiting

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Нуль означає лише відсутність очікуваної відповіді. Він не підтверджує успішне застосування навички або заклинання на сервері.

Перевірений фрагмент C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Waiting`.

#### 3. GetWaitTargetQueue

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Нуль означає лише відсутність очікуваної відповіді. Він не підтверджує успішне застосування навички або заклинання на сервері.

Перевірений фрагмент C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWaitTargetQueue`.

Integer 1 - є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0 - черга порожня. Не наявність відкритого курсора; для курсору використовуйте TargetPresent/Targeting.


## Приклади

### Перевірити підготовку

```vb
# Перевірити підготовку
#
# Перевіряє, чи залишилися підготовлені відповіді у черзі target.
#
# Integer 1 - є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0
# черга порожня. Не наявність відкритого курсора; для курсору використовуйте
# TargetPresent/Targeting.

SUB Main()
    # Після WaitTargetSelf та до серверного target очікується 1.
    # CancelWaitTarget прибирає чергу; наступна перевірка дасть 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**Пояснення параметрів і виконання:**

- Після WaitTargetSelf та до серверного target очікується 1.
- CancelWaitTarget прибирає чергу; наступна перевірка дасть 0.

### Обмежено дочекатися витрачання відповіді

```vb
# Обмежено дочекатися витрачання відповіді
#
# Перевіряє, чи залишилися підготовлені відповіді у черзі target.
#
# Integer 1 - є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0
# черга порожня. Не наявність відкритого курсора; для курсору використовуйте
# TargetPresent/Targeting.

SUB Main()
    # Параметрів перевірки немає. WAIT=50 мс, максимум 20 очікувань.
    # При відповіді, що залишилася, він скасовується. Перевірку результату серверної дії додайте
    # окремо.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Параметрів перевірки немає. WAIT=50 мс, максимум 20 очікувань.
- При відповіді, що залишилася, він скасовується. Перевірку результату серверної дії додайте окремо.

### Показати різницю між чергою та прицілом

```vb
# Показати різницю між чергою та прицілом
#
# Перевіряє, чи залишилися підготовлені відповіді у черзі target.
#
# Integer 1 - є невідмінна відкладена мета об'єкта, тайла або скасування наступного прицілу; 0
# черга порожня. Не наявність відкритого курсора; для курсору використовуйте
# TargetPresent/Targeting.

SUB Main()
    # Перший рядок показує відкладені відповіді, другий стан прицілу.
    # Можлива черга без курсору та курсор без черги; ці значення не взаємозамінні.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Пояснення параметрів і виконання:**

- Перший рядок показує відкладені відповіді, другий стан прицілу.
- Можлива черга без курсору та курсор без черги; ці значення не взаємозамінні.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
