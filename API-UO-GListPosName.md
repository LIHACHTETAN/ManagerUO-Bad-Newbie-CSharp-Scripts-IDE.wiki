# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает имя записи по её позиции для перебора правил.

## Точный синтаксис

```text
UO.GListPosName(index:Integer) -> String
```

## Параметры

- `index` — Integer: индекс от 0 до GListSize()-1 включительно. Это не serial, graphic или количество единиц в стопке.

## Возвращает

String — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой ключ тоже возвращает "".

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Читает имя записи по её позиции для перебора правил.

#### 1. GListPosName

GListPosName проверяет 0 <= index < Count и читает Key; иначе String.Empty.

String — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой ключ тоже возвращает "".

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListPosName`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListPosName — 1

```vb
# GListPosName — 1
#
# Читает имя записи по её позиции для перебора правил.
#
# String — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой
# ключ тоже возвращает "".

SUB Main()
    # Индекс 0 означает первое правило. Перед чтением проверяется, что список не пуст.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Индекс 0 означает первое правило. Перед чтением проверяется, что список не пуст.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Читает имя записи по её позиции для перебора правил.
#
# String — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой
# ключ тоже возвращает "".

SUB Main()
    # HasEntry возвращает TRUE для записанного нулевого счётчика и FALSE для отсутствующего имени.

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

**Разбор параметров и выполнения:**

- HasEntry возвращает TRUE для записанного нулевого счётчика и FALSE для отсутствующего имени.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Читает имя записи по её позиции для перебора правил.
#
# String — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой
# ключ тоже возвращает "".

SUB Main()
    # Повторная запись BANDAGE меняет написание имени на первой позиции; gold остаётся второй.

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

**Разбор параметров и выполнения:**

- Повторная запись BANDAGE меняет написание имени на первой позиции; gold остаётся второй.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
