# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ім’я запису за позицією під час перебору правил.

## Точний синтаксис

```text
UO.GListPosName(index:Integer) -> String
```

## Параметри

- `index` — Integer від 0 до GListSize()-1. Це не serial, graphic чи кількість у стосі.

## Повертає

String — ім’я з останнім записаним регістром. Хибний індекс або порожній ключ дають "".

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Читає ім’я запису за позицією під час перебору правил.

#### 1. GListPosName

GListPosName перевіряє 0 <= index < Count: Key або String.Empty.

String — ім’я з останнім записаним регістром. Хибний індекс або порожній ключ дають "".

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListPosName`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListPosName — 1

```vb
# GListPosName — 1
#
# Читає ім’я запису за позицією під час перебору правил.
#
# String — ім’я з останнім записаним регістром. Хибний індекс або порожній ключ дають "".

SUB Main()
    # Індекс 0 — перше правило; спочатку перевіряється непорожність.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 0 — перше правило; спочатку перевіряється непорожність.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Читає ім’я запису за позицією під час перебору правил.
#
# String — ім’я з останнім записаним регістром. Хибний індекс або порожній ключ дають "".

SUB Main()
    # HasEntry дає TRUE для нульового лічильника та FALSE для відсутнього імені.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Пояснення параметрів і виконання:**

- HasEntry дає TRUE для нульового лічильника та FALSE для відсутнього імені.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Читає ім’я запису за позицією під час перебору правил.
#
# String — ім’я з останнім записаним регістром. Хибний індекс або порожній ключ дають "".

SUB Main()
    # Регістр першого імені змінюється на BANDAGE; gold залишається другим.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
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

- Регістр першого імені змінюється на BANDAGE; gold залишається другим.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
