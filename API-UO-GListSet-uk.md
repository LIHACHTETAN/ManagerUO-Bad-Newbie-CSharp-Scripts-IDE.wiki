# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Записує іменоване значення до тимчасового списку, наприклад graphic правила чи лічильник.

## Точний синтаксис

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Параметри

- `nameValue` — Any перетворюється на рядок. Регістр не враховується: bandage та BANDAGE — один ключ. Рекомендовано непорожнє ім’я; порожнє теж дозволене.
- `value` — Any: зберігає значення BASIC та його тип, наприклад Integer graphic/лічильника або String режиму. Предмет у грі не створюється.

## Повертає

Unit — значення не повертається.

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Записує іменоване значення до тимчасового списку, наприклад graphic правила чи лічильник.

#### 1. GListSet

GListSet: ToString імені, FindIndex/OrdinalIgnoreCase, заміна пари або Add.

Unit — значення не повертається.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListSet`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListSet — 1

```vb
# GListSet — 1
#
# Записує іменоване значення до тимчасового списку, наприклад graphic правила чи лічильник.
#
# Unit — значення не повертається.

SUB Main()
    # bandage/gold — правила з graphic. BANDAGE замінює перше без третього запису.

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

- bandage/gold — правила з graphic. BANDAGE замінює перше без третього запису.

### GListSet — 2

```vb
# GListSet — 2
#
# Записує іменоване значення до тимчасового списку, наприклад graphic правила чи лічильник.
#
# Unit — значення не повертається.

SUB Main()
    # processed зростає від 0 до 3 за три кроки; предмети не переміщуються.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Пояснення параметрів і виконання:**

- processed зростає від 0 до 3 за три кроки; предмети не переміщуються.

### GListSet — 3

```vb
# GListSet — 3
#
# Записує іменоване значення до тимчасового списку, наприклад graphic правила чи лічильник.
#
# Unit — значення не повертається.

SUB Main()
    # mode — рядок, limit — число 2. Умова вибирає гілку з двома кроками.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- mode — рядок, limit — число 2. Умова вибирає гілку з двома кроками.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
