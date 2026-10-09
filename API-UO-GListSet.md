# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.

## Точный синтаксис

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Параметры

- `nameValue` — Any преобразуется в строку. Имена сравниваются без учёта регистра: "bandage" и "BANDAGE" — один ключ. Рекомендуется непустое строковое имя; пустое имя тоже допустимо.
- `value` — Any: сохраняется значение BASIC с его типом, а не только строка. Например, Integer graphic, число счётчика или String режима. Сохранение не создаёт предмет в игре.

## Возвращает

Unit — результата нет; отдельная команда, без присваивания.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.

#### 1. GListSet

GListSet вызывает ToString для имени, FindIndex с OrdinalIgnoreCase, затем заменяет пару либо Add в конец.

Unit — результата нет; отдельная команда, без присваивания.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListSet`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListSet — 1

```vb
# GListSet — 1
#
# Записывает именованное значение во временный список: например, graphic правила лута или
# счётчик обработанных предметов.
#
# Unit — результата нет; отдельная команда, без присваивания.

SUB Main()
    # bandage и gold — имена правил, числа — graphic. BANDAGE заменяет первую запись, не создаёт
    # третью; вывод показывает порядок.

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

- bandage и gold — имена правил, числа — graphic. BANDAGE заменяет первую запись, не создаёт третью; вывод показывает порядок.

### GListSet — 2

```vb
# GListSet — 2
#
# Записывает именованное значение во временный список: например, graphic правила лута или
# счётчик обработанных предметов.
#
# Unit — результата нет; отдельная команда, без присваивания.

SUB Main()
    # processed начинается с 0. Три шага увеличивают сохранённый счётчик до 3; игровые предметы
    # здесь не перемещаются.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Разбор параметров и выполнения:**

- processed начинается с 0. Три шага увеличивают сохранённый счётчик до 3; игровые предметы здесь не перемещаются.

### GListSet — 3

```vb
# GListSet — 3
#
# Записывает именованное значение во временный список: например, graphic правила лута или
# счётчик обработанных предметов.
#
# Unit — результата нет; отдельная команда, без присваивания.

SUB Main()
    # mode — строка, limit — число 2. Режим выбирает ветку, число ограничивает обработку двумя
    # шагами.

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

**Разбор параметров и выполнения:**

- mode — строка, limit — число 2. Режим выбирает ветку, число ограничивает обработку двумя шагами.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
