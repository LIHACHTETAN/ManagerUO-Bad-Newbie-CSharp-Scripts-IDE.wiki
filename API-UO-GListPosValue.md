# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает значение записи по позиции, например graphic из заранее заполненного списка.

## Точный синтаксис

```text
UO.GListPosValue(index:Integer) -> Any
```

## Параметры

- `index` — Integer: индекс от 0 до GListSize()-1 включительно. Это не serial, graphic или количество единиц в стопке.

## Возвращает

Any — значение с сохранённым типом; недопустимый индекс возвращает Integer 0. Проверяйте границы, так как настоящий 0 допустим.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Читает значение записи по позиции, например graphic из заранее заполненного списка.

#### 1. GListPosValue

GListPosValue проверяет те же границы и читает Value; иначе InjectionValue.Zero.

Any — значение с сохранённым типом; недопустимый индекс возвращает Integer 0. Проверяйте границы, так как настоящий 0 допустим.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListPosValue`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Читает значение записи по позиции, например graphic из заранее заполненного списка.
#
# Any — значение с сохранённым типом; недопустимый индекс возвращает Integer 0. Проверяйте
# границы, так как настоящий 0 допустим.

SUB Main()
    # Индекс 1 выбирает второе правило gold. Проверка границ предшествует чтению значения.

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

**Разбор параметров и выполнения:**

- Индекс 1 выбирает второе правило gold. Проверка границ предшествует чтению значения.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Читает значение записи по позиции, например graphic из заранее заполненного списка.
#
# Any — значение с сохранённым типом; недопустимый индекс возвращает Integer 0. Проверяйте
# границы, так как настоящий 0 допустим.

SUB Main()
    # Перебор ищет graphic бинта в правилах, а не предмет в мире; никаких игровых запросов не
    # отправляется.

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

**Разбор параметров и выполнения:**

- Перебор ищет graphic бинта в правилах, а не предмет в мире; никаких игровых запросов не отправляется.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Читает значение записи по позиции, например graphic из заранее заполненного списка.
#
# Any — значение с сохранённым типом; недопустимый индекс возвращает Integer 0. Проверяйте
# границы, так как настоящий 0 допустим.

SUB Main()
    # Индекс 0 существует, поэтому значение 0 является действительным счётчиком; проверка значения
    # на ненулевое здесь была бы ошибкой.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Индекс 0 существует, поэтому значение 0 является действительным счётчиком; проверка значения на ненулевое здесь была бы ошибкой.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
