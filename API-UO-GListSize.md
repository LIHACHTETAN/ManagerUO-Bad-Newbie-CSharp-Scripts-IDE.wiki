# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.

## Точный синтаксис

```text
UO.GListSize() -> Integer
```

## Параметры

Параметров нет.

## Возвращает

Integer >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.

#### 1. GListSize

GListSize читает Count у private globalList.

Integer >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListSize`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListSize — 1

```vb
# GListSize — 1
#
# Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.
#
# Integer >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

SUB Main()
    # Пустой набор прекращает процедуру до обработки правил.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пустой набор прекращает процедуру до обработки правил.

### GListSize — 2

```vb
# GListSize — 2
#
# Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.
#
# Integer >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

SUB Main()
    # Два правила перебираются по индексам 0 и 1; условие i < Size не допускает обращения к индексу
    # 2.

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

**Разбор параметров и выполнения:**

- Два правила перебираются по индексам 0 и 1; условие i < Size не допускает обращения к индексу 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.
#
# Integer >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

SUB Main()
    # Замена BANDAGE не увеличивает число имён; до и после Size равно 2.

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

**Разбор параметров и выполнения:**

- Замена BANDAGE не увеличивает число имён; до и после Size равно 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
