# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає значення за позицією, наприклад graphic із підготовленого списку.

## Точний синтаксис

```text
UO.GListPosValue(index:Integer) -> Any
```

## Параметри

- `index` — Integer від 0 до GListSize()-1. Це не serial, graphic чи кількість у стосі.

## Повертає

Any — збережене типізоване значення; хибний індекс дає Integer 0. Справжній нуль також допустимий.

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Читає значення за позицією, наприклад graphic із підготовленого списку.

#### 1. GListPosValue

GListPosValue перевіряє ті самі межі: Value або InjectionValue.Zero.

Any — збережене типізоване значення; хибний індекс дає Integer 0. Справжній нуль також допустимий.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListPosValue`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Читає значення за позицією, наприклад graphic із підготовленого списку.
#
# Any — збережене типізоване значення; хибний індекс дає Integer 0. Справжній нуль також
# допустимий.

SUB Main()
    # Індекс 1 — друге правило gold; межі перевіряються до читання.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 1 — друге правило gold; межі перевіряються до читання.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Читає значення за позицією, наприклад graphic із підготовленого списку.
#
# Any — збережене типізоване значення; хибний індекс дає Integer 0. Справжній нуль також
# допустимий.

SUB Main()
    # Цикл шукає graphic у правилах, не предмет у світі; пакетів немає.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- Цикл шукає graphic у правилах, не предмет у світі; пакетів немає.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Читає значення за позицією, наприклад graphic із підготовленого списку.
#
# Any — збережене типізоване значення; хибний індекс дає Integer 0. Справжній нуль також
# допустимий.

SUB Main()
    # Індекс 0 існує, тож нуль — правильний лічильник, а не ознака відсутності.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 0 існує, тож нуль — правильний лічильник, а не ознака відсутності.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
