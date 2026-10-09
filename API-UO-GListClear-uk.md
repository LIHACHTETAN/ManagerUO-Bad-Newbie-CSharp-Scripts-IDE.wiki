# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає весь тимчасовий список перед новою серією дій.

## Точний синтаксис

```text
UO.GListClear() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення не повертається. Після очищення Size дорівнює 0.

## Поведінка

- Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.
- Нове ім’я додається в кінець. Повторне ім’я замінює значення та регістр на тому самому місці. Читання нічого не видаляє. Не очищайте та не доповнюйте список під час перебору зі сталими індексами.
- Локальні операції без пакетів, пошуку предметів і затримки. Set/Get послідовно шукають ім’я; для великих наборів краще Dictionary. Окремого видалення одного ключа немає; Clear видаляє все.

### Внутрішні функції: від виклику до результату

Очищає весь тимчасовий список перед новою серією дій.

#### 1. GListClear

GListClear викликає Clear приватного globalList.

Unit — значення не повертається. Після очищення Size дорівнює 0.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GListClear`.

Список належить одному runtime. Окремі запуски мають окремі списки. Команди не пишуть файл і не входять до збереженого стану профілю; новий runtime починає з порожнього списку. GList відокремлений від VAR/Dim та UO.SetGlobal.


## Приклади

### GListClear — 1

```vb
# GListClear — 1
#
# Очищає весь тимчасовий список перед новою серією дій.
#
# Unit — значення не повертається. Після очищення Size дорівнює 0.

SUB Main()
    # Clear прибирає обидва правила; Size підтверджує порожнечу. Предмети залишаються.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Clear прибирає обидва правила; Size підтверджує порожнечу. Предмети залишаються.

### GListClear — 2

```vb
# GListClear — 2
#
# Очищає весь тимчасовий список перед новою серією дій.
#
# Unit — значення не повертається. Після очищення Size дорівнює 0.

SUB Main()
    # Після очищення додається лише ore з graphic 0x19B9.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- Після очищення додається лише ore з graphic 0x19B9.

### GListClear — 3

```vb
# GListClear — 3
#
# Очищає весь тимчасовий список перед новою серією дій.
#
# Unit — значення не повертається. Після очищення Size дорівнює 0.

SUB Main()
    # Скопійоване число retained залишається після очищення; записів уже 0.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Пояснення параметрів і виконання:**

- Скопійоване число retained залишається після очищення; записів уже 0.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
