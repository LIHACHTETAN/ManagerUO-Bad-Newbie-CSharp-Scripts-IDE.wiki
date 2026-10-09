# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє одне правило екіпіровки або всі правила поточного скриптового runtime. Корисно перед переналаштуванням наборів або вимкненням тимчасового пріоритету.

## Точний синтаксис

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Параметри

- `name` — Необов'язкове ім'я, передане SetClassMask. Реєстр не важливий. Без жодних аргументів видаляються всі правила цього runtime. Це не ряд пріоритетів: "mage|tank" тут неприпустимо; видаляйте по одному або викличте без аргументів.

## Повертає

Integer – кількість віддалених правил. З ім'ям 1 означає видалено, 0 - такого правила не було. Без аргументів повертається 0..N, не логічний прапор. Тому загальний результат порівнюйте з 0, а не з true.

## Поведінка

- Не скасовує вже відправлену атаку та не зупиняє скрипт. Не змінює екіпірування персонажів.
- Після видалення ім'я залишається невідомим наступного AttackNearest. Видаліть його також із classMask або зареєструйте знову; невідоме ім'я блокує весь вибір.
- Чужі runtime та їхні правила не торкаються. Для звичайного пошуку без класів використовуйте classMask=-1, а не порожній набір обов'язкового одягу.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ClearClassMask

Видаляє запис або очищає словник цього блоку runtime.

Повертає кількість видалених записів.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

Знімок правил вибору, що вже виконується, залишається незмінним; Наступний дзвінок побачить новий набір.


## Приклади

### Видалити тимчасовий клас і використовувати решту

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # У рядку немає віддаленого імені.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Вилучення не перемикає зброю та не завершує бій. Воно змінює лише подальшу класифікацію.

### Перестворити всі правила для іншого завдання

```vb
SUB Main()
    # Видаляємо попередні правила тільки цього runtime, потім створюємо нові.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- removed – кількість віддалених правил. Новий набір створюється в тому ж runtime, без перезапуску клієнта.

### Скинути правила та перейти до звичайної найближчої мети

```vb
SUB Main()
    # Скидання не скасовує стару атаку; він впливає подальший вибір.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Очевидно відключаємо фільтр одягу.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Не надсилайте видаленого імені: результат був би 0. -1 вимикає лише одяг; Інші фільтри продовжують працювати.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
