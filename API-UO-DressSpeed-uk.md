# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає або задає паузу між операціями спорядження в поточному runtime, щоб узгодити темп запитів із правилами сервера.

## Точний синтаксис

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Параметри

- `value` — Необов’язкові мілісекунди. Без аргументу — читання; з аргументом — обмеження 10..10000. Початкове значення може бути 0, доки паузу не задано; записати 0 цією командою не можна.

## Повертає

Без аргументу: Integer, поточні мілісекунди. З аргументом: Unit, значення немає; окремо прочитайте UO.DressSpeed(). Це не Boolean.

## Поведінка

- EquipItems/UnequipItems застосовують DressSpeed після прийнятого запиту перед наступним елементом; Disarm/Undress — після зайнятого шару. Прийняте зняття також дотримується DropDelay. Інші runtime не змінюються; зменшення пауз не скасовує правил сервера.
- [UO.EquipItems](API-UO-EquipItems-uk) · [UO.UnequipItems](API-UO-UnequipItems-uk) · [UO.DressSpeed](API-UO-DressSpeed-uk) · [UO.DropDelay](API-UO-DropDelay-uk) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-uk)

### Внутрішні функції: від виклику до результату

EquipItems/UnequipItems застосовують DressSpeed після прийнятого запиту перед наступним елементом; Disarm/Undress — після зайнятого шару. Прийняте зняття також дотримується DropDelay. Інші runtime не змінюються; зменшення пауз не скасовує правил сервера.

#### 1. SetDressSpeed

Необов’язкові мілісекунди. Без аргументу — читання; з аргументом — обмеження 10..10000. Початкове значення може бути 0, доки паузу не задано; записати 0 цією командою не можна.

C# void: поверненого значення немає.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetDressSpeed`.




## Приклади

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Читає або задає паузу між операціями спорядження в поточному runtime, щоб узгодити темп
# запитів із правилами сервера.
#
# Без аргументу: Integer, поточні мілісекунди. З аргументом: Unit, значення немає; окремо
# прочитайте UO.DressSpeed(). Це не Boolean.

SUB Main()
    # Прочитати паузу та вибрати мінімум для наступного набору; 0 означає ще не задану затримку.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Пояснення параметрів і виконання:**

- Прочитати паузу та вибрати мінімум для наступного набору; 0 означає ще не задану затримку.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Читає або задає паузу між операціями спорядження в поточному runtime, щоб узгодити темп
# запитів із правилами сервера.
#
# Без аргументу: Integer, поточні мілісекунди. З аргументом: Unit, значення немає; окремо
# прочитайте UO.DressSpeed(). Це не Boolean.

SUB Main()
    # Задати 350 мс і окремо прочитати значення. Setter повертає Unit, його результат не присвоюють
    # змінній.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Пояснення параметрів і виконання:**

- Задати 350 мс і окремо прочитати значення. Setter повертає Unit, його результат не присвоюють змінній.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Читає або задає паузу між операціями спорядження в поточному runtime, щоб узгодити темп
# запитів із правилами сервера.
#
# Без аргументу: Integer, поточні мілісекунди. З аргументом: Unit, значення немає; окремо
# прочитайте UO.DressSpeed(). Це не Boolean.

SUB Main()
    # ConfigureDressDelay приймає налаштування скрипту. 15000 обмежується до 10000 мс; помічник
    # повертає фактично збережене значення.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Пояснення параметрів і виконання:**

- ConfigureDressDelay приймає налаштування скрипту. 15000 обмежується до 10000 мс; помічник повертає фактично збережене значення.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
