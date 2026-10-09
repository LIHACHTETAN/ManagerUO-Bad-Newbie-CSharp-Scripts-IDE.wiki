# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі пари, збережені SetBadLocation.

## Точний синтаксис

```text
UO.ClearBadLocationList() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.

## Поведінка

- Не змінює карту, персонажів чи перешкоди на сервері. Очищається лише прикладний список runtime.
- Вже отриманий масив шляху і знімок заборони маршруту, що йде, не змінюються. Для нового результату повторіть запит або запустіть рух знову. Список SetBadObject очищується окремо.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі пари, збережені SetBadLocation. Читається чи змінюється стан `BadLocations`. Не змінює карту, персонажів чи перешкоди на сервері. Очищається лише прикладний список runtime. Вже отриманий масив шляху і знімок заборони маршруту, що йде, не змінюються. Для нового результату повторіть запит або запустіть рух знову. Список SetBadObject очищується окремо.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.


## Приклади

### Очистити список

```vb
# Очистити список
#
# Видаляє всі пари, збережені SetBadLocation.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не
# число кроків.

SUB Main()
    # Параметрів немає.
    # Значення, що повертається, немає.

    # Параметрів немає.
    UO.ClearBadLocationList()
END SUB
```

**Пояснення параметрів і виконання:**

- Параметрів немає.
- Значення, що повертається, немає.

### Новий набір заборон

```vb
# Новий набір заборон
#
# Видаляє всі пари, збережені SetBadLocation.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не
# число кроків.

SUB Main()
    # Спочатку видаляються попередні пари, потім додається нова.
    # Це не фізична перешкода та не зміна клієнтської картки.

    # Спочатку видаляються попередні пари, потім додається нова.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку видаляються попередні пари, потім додається нова.
- Це не фізична перешкода та не зміна клієнтської картки.

### Повторити розрахунок після очищення

```vb
# Повторити розрахунок після очищення
#
# Видаляє всі пари, збережені SetBadLocation.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не
# число кроків.

SUB Main()
    # Мета - чотири клітини на схід, Optimized = TRUE, Accuracy = 0.
    # Порожній масив після очищення може пояснюватись звичайною перешкодою або лімітом пошуку.

    # Мета - чотири клітини на схід, Optimized = TRUE, Accuracy = 0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Мета - чотири клітини на схід, Optimized = TRUE, Accuracy = 0.
- Порожній масив після очищення може пояснюватись звичайною перешкодою або лімітом пошуку.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
