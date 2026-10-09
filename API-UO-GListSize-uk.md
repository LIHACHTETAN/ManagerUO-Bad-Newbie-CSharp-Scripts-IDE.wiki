# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Рахує іменовані записи для перевірки порожнечі або перебору.

## Точний синтаксис

```text
UO.GListSize() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer >= 0 — кількість унікальних імен, не предметів чи одиниць у стосах.

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Рахує іменовані записи для перевірки порожнечі або перебору.

#### 1. GListSize

GListSize читає Count приватного globalList.

Integer >= 0 — кількість унікальних імен, не предметів чи одиниць у стосах.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListSize`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListSize — 1

```vb
# GListSize — 1
#
# Рахує іменовані записи для перевірки порожнечі або перебору.
#
# Integer >= 0 — кількість унікальних імен, не предметів чи одиниць у стосах.

SUB Main()
    # Порожній набір завершує процедуру до обробки.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній набір завершує процедуру до обробки.

### GListSize — 2

```vb
# GListSize — 2
#
# Рахує іменовані записи для перевірки порожнечі або перебору.
#
# Integer >= 0 — кількість унікальних імен, не предметів чи одиниць у стосах.

SUB Main()
    # Індекси 0 і 1 допустимі; i < Size не допускає індекс 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- Індекси 0 і 1 допустимі; i < Size не допускає індекс 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Рахує іменовані записи для перевірки порожнечі або перебору.
#
# Integer >= 0 — кількість унікальних імен, не предметів чи одиниць у стосах.

SUB Main()
    # Заміна BANDAGE залишає Size рівним 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Заміна BANDAGE залишає Size рівним 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
