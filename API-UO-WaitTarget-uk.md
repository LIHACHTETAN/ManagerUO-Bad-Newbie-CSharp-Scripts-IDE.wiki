# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

## Точний синтаксис

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Параметри

- `target` — Позитивний дозволений serial/аліас ставиться безпосередньо, інші параметри ігноруються. 0 або -1 включає пошук; інший числовий sentinel скасовує наступну мету.
- `type` — Необов'язковий graphic/type чи маска типів; -1 без обмеження. Названі типи дозволяє ResolveType/ParseTypeMask.
- `color` — Необов'язковий hue: -1 або 0xFFFF без обмеження.
- `distance` — Необов'язковий максимум відстані у клітинах; за замовчуванням GetFindDistance. Розбір ResolveCompactDistance допускає спеціальні значення згідно з налаштуваннями пошуку.
- `notoriety` — Необов'язковий номер/маска notoriety. Непорожня маска обмежує кандидатів Mobile; без неї розглядаються mobiles та world items.
- `nearest` — Необов'язковий Boolean, за умовчанням TRUE: сортує на відстані, потім serial.
- `maxZ` — Необов'язковий максимум abs(Z-selfZ), за замовчуванням GetFindVertical.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.
- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. CompactWaitTarget

Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetObject`.

Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

    # Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
    UO.WaitTarget("self")
End Sub
```

**Пояснення параметрів і виконання:**

- Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

### Явний варіант

```vb
# Явний варіант
#
# Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри;
    # дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

    # При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Пояснення параметрів і виконання:**

- При пошуку виключає self, serial=0, стандартний ignore list і вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel — повідомлення та
    # CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам
    # WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

    # Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Пояснення параметрів і виконання:**

- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel - повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
