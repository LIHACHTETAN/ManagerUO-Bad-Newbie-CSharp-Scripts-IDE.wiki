# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает значение из временного списка по имени правила или счётчика.

## Точный синтаксис

```text
UO.GListGet(nameValue:Any) -> Any
```

## Параметры

- `nameValue` — Any преобразуется в строку. Имена сравниваются без учёта регистра: "bandage" и "BANDAGE" — один ключ. Рекомендуется непустое строковое имя; пустое имя тоже допустимо.

## Возвращает

Any — сохранённое значение с прежним типом. Если ключа нет, Integer 0. Сохранённый 0 неотличим от отсутствия по одному GListGet; проверяйте имена.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Читает значение из временного списка по имени правила или счётчика.

#### 1. GListGet

GListGet делает такой же поиск имени и возвращает Value найденной пары либо InjectionValue.Zero.

Any — сохранённое значение с прежним типом. Если ключа нет, Integer 0. Сохранённый 0 неотличим от отсутствия по одному GListGet; проверяйте имена.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListGet`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListGet — 1

```vb
# GListGet — 1
#
# Читает значение из временного списка по имени правила или счётчика.
#
# Any — сохранённое значение с прежним типом. Если ключа нет, Integer 0. Сохранённый 0 неотличим
# от отсутствия по одному GListGet; проверяйте имена.

SUB Main()
    # BANDAGE находит ключ bandage. 0x0E21 — graphic бинта, не его уникальный serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- BANDAGE находит ключ bandage. 0x0E21 — graphic бинта, не его уникальный serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Читает значение из временного списка по имени правила или счётчика.
#
# Any — сохранённое значение с прежним типом. Если ключа нет, Integer 0. Сохранённый 0 неотличим
# от отсутствия по одному GListGet; проверяйте имена.

SUB Main()
    # Полная функция HasEntry перебирает имена; так 0 в processed отличается от отсутствующего
    # missing. Для собственных ключей здесь использованы ASCII-имена.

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

- Полная функция HasEntry перебирает имена; так 0 в processed отличается от отсутствующего missing. Для собственных ключей здесь использованы ASCII-имена.

### GListGet — 3

```vb
# GListGet — 3
#
# Читает значение из временного списка по имени правила или счётчика.
#
# Any — сохранённое значение с прежним типом. Если ключа нет, Integer 0. Сохранённый 0 неотличим
# от отсутствия по одному GListGet; проверяйте имена.

SUB Main()
    # delay — число миллисекунд; WAIT вызывается только для значения в диапазоне 50–5000. Пример
    # ждёт 350 мс.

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

**Разбор параметров и выполнения:**

- delay — число миллисекунд; WAIT вызывается только для значения в диапазоне 50–5000. Пример ждёт 350 мс.

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
