# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє наявність активного курсора вибору мети клієнта.

## Точний синтаксис

```text
UO.TargetPresent() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer 1 - TargetManager.IsTargeting встановлений; 0 - активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читає стан один раз; не чекає появи курсору.
- Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє наявність активного курсора вибору мети клієнта.

Зареєстровані форми:
```text
UO.TargetPresent() -> Any
```

Читає стан один раз; не чекає появи курсору.

Перевірений фрагмент C#:
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

Перевірений фрагмент C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsTargeting`.

#### 3. IsTargeting

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

Перевірений фрагмент C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsTargeting`.

Integer 1 - TargetManager.IsTargeting встановлений; 0 - активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.


## Приклади

### Показати стан

```vb
# Показати стан
#
# Перевіряє наявність активного курсора вибору мети клієнта.
#
# Integer 1 - TargetManager.IsTargeting встановлений; 0 - активного курсору немає. Враховується та
# локальний callback-приціл. Це не serial та не стан черги WaitTarget.

SUB Main()
    # Аргументів немає.
    # Виводиться 1 або 0.

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

### Скасувати відкритий курсор

```vb
# Скасувати відкритий курсор
#
# Перевіряє наявність активного курсора вибору мети клієнта.
#
# Integer 1 - TargetManager.IsTargeting встановлений; 0 - активного курсору немає. Враховується та
# локальний callback-приціл. Це не serial та не стан черги WaitTarget.

SUB Main()
    # Умову перевіряє активний курсор.
    # CancelTarget у цьому клієнті також очищає підготовлені відповіді.

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Умову перевіряє активний курсор.
- CancelTarget у цьому клієнті також очищає підготовлені відповіді.

### Після запиту ігрової дії

```vb
# Після запиту ігрової дії
#
# Перевіряє наявність активного курсора вибору мети клієнта.
#
# Integer 1 - TargetManager.IsTargeting встановлений; 0 - активного курсору немає. Враховується та
# локальний callback-приціл. Це не serial та не стан черги WaitTarget.

SUB Main()
    # UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
    # TargetToObject відповідає тільки активний серверний target; при тайм-ауті гілка не
    # виконується.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
- TargetToObject відповідає тільки активний серверний target; при тайм-ауті гілка не виконується.

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
