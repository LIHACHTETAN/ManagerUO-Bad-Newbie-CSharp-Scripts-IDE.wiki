# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает весь временный список перед новой серией действий.

## Точный синтаксис

```text
UO.GListClear() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — результата нет. После очистки GListSize() возвращает 0.

## Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

### Внутренние функции: от вызова до результата

Очищает весь временный список перед новой серией действий.

#### 1. GListClear

GListClear вызывает Clear у private globalList.

Unit — результата нет. После очистки GListSize() возвращает 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GListClear`.

Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не VAR/Dim и не UO.SetGlobal.


## Примеры

### GListClear — 1

```vb
# GListClear — 1
#
# Очищает весь временный список перед новой серией действий.
#
# Unit — результата нет. После очистки GListSize() возвращает 0.

SUB Main()
    # Clear удаляет оба правила, Size подтверждает пустоту. Предметы персонажа остаются на месте.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Clear удаляет оба правила, Size подтверждает пустоту. Предметы персонажа остаются на месте.

### GListClear — 2

```vb
# GListClear — 2
#
# Очищает весь временный список перед новой серией действий.
#
# Unit — результата нет. После очистки GListSize() возвращает 0.

SUB Main()
    # Старые правила удаляются перед добавлением ore; перебор показывает только новое правило с
    # graphic 0x19B9.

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

**Разбор параметров и выполнения:**

- Старые правила удаляются перед добавлением ore; перебор показывает только новое правило с graphic 0x19B9.

### GListClear — 3

```vb
# GListClear — 3
#
# Очищает весь временный список перед новой серией действий.
#
# Unit — результата нет. После очистки GListSize() возвращает 0.

SUB Main()
    # Число, ранее прочитанное в retained, остаётся доступным после очистки списка. Список уже
    # содержит 0 записей.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Разбор параметров и выполнения:**

- Число, ранее прочитанное в retained, остаётся доступным после очистки списка. Список уже содержит 0 записей.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
