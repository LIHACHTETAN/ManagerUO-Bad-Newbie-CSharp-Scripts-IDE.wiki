# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає тимчасове правило або лічильник за ім’ям.

## Точний синтаксис

```text
UO.GListGet(nameValue:Any) -> Any
```

## Параметри

- `nameValue` — Any перетворюється на рядок. Регістр не враховується: bandage та BANDAGE — один ключ. Рекомендовано непорожнє ім’я; порожнє теж дозволене.

## Повертає

Any — збережене значення з його типом. Відсутній ключ дає Integer 0, як і збережений нуль.

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Читає тимчасове правило або лічильник за ім’ям.

#### 1. GListGet

GListGet: пошук імені, Value знайденої пари або InjectionValue.Zero.

Any — збережене значення з його типом. Відсутній ключ дає Integer 0, як і збережений нуль.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListGet`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListGet — 1

```vb
# GListGet — 1
#
# Читає тимчасове правило або лічильник за ім’ям.
#
# Any — збережене значення з його типом. Відсутній ключ дає Integer 0, як і збережений нуль.

SUB Main()
    # BANDAGE знаходить bandage. 0x0E21 — graphic бинта, не serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- BANDAGE знаходить bandage. 0x0E21 — graphic бинта, не serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Читає тимчасове правило або лічильник за ім’ям.
#
# Any — збережене значення з його типом. Відсутній ключ дає Integer 0, як і збережений нуль.

SUB Main()
    # Повна HasEntry перебирає ASCII-імена й відрізняє записаний нуль від відсутнього ключа.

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

- Повна HasEntry перебирає ASCII-імена й відрізняє записаний нуль від відсутнього ключа.

### GListGet — 3

```vb
# GListGet — 3
#
# Читає тимчасове правило або лічильник за ім’ям.
#
# Any — збережене значення з його типом. Відсутній ключ дає Integer 0, як і збережений нуль.

SUB Main()
    # delay — мілісекунди. Перевірка 50–5000 дозволяє WAIT(350).

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- delay — мілісекунди. Перевірка 50–5000 дозволяє WAIT(350).

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
