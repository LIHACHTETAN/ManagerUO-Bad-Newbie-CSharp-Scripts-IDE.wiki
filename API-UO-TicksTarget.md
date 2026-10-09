# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их вызывающие оболочки.

## Точный синтаксис

```text
UO.TicksTarget() -> Integer
```

## Параметры

Параметров нет.

## Возвращает

Integer — значение UO.Timer в момент подготовки, в десятых долях секунды от запуска runtime. До первой такой подготовки — 0. Это отметка, не длительность ожидания, не миллисекунды и не ID цели.

## Поведение

- Непосредственные TargetToObject/TargetToTile/TargetToXYZ не подготавливают очередь и эту отметку не обновляют.
- Некоторые команды поиска ставят ответ напрямую через bridge; TicksTarget не является универсальным временем любого изменения target.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. TicksTarget

Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их вызывающие оболочки.

Зарегистрированные формы:
```text
UO.TicksTarget() -> Integer
```

Непосредственные TargetToObject/TargetToTile/TargetToXYZ не подготавливают очередь и эту отметку не обновляют.

Проверенный фрагмент C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `TicksTarget`.

Integer — значение UO.Timer в момент подготовки, в десятых долях секунды от запуска runtime. До первой такой подготовки — 0. Это отметка, не длительность ожидания, не миллисекунды и не ID цели.


## Примеры

### Запомнить момент подготовки

```vb
# Запомнить момент подготовки
#
# Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их
# вызывающие оболочки.
#
# Integer — значение UO.Timer в момент подготовки, в десятых долях секунды от запуска runtime.
# До первой такой подготовки — 0. Это отметка, не длительность ожидания, не миллисекунды и не ID
# цели.

SUB Main()
    # Аргументов нет; WaitTargetSelf обновляет отметку.
    # stamp измеряется десятыми долями секунды.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Разбор параметров и выполнения:**

- Аргументов нет; WaitTargetSelf обновляет отметку.
- stamp измеряется десятыми долями секунды.

### Вычислить прошедшее время

```vb
# Вычислить прошедшее время
#
# Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их
# вызывающие оболочки.
#
# Integer — значение UO.Timer в момент подготовки, в десятых долях секунды от запуска runtime.
# До первой такой подготовки — 0. Это отметка, не длительность ожидания, не миллисекунды и не ID
# цели.

SUB Main()
    # WAIT=250 миллисекунд.
    # Из-за дискретности отметки elapsed обычно 2 или 3, а не 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Разбор параметров и выполнения:**

- WAIT=250 миллисекунд.
- Из-за дискретности отметки elapsed обычно 2 или 3, а не 250.

### Убедиться в одинаковом времени для числового serial

```vb
# Убедиться в одинаковом времени для числового serial
#
# Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их
# вызывающие оболочки.
#
# Integer — значение UO.Timer в момент подготовки, в десятых долях секунды от запуска runtime.
# До первой такой подготовки — 0. Это отметка, не длительность ожидания, не миллисекунды и не ID
# цели.

SUB Main()
    # selfId — Integer serial своего персонажа.
    # Числовая форма обновляет отметку, как строковая; параметров у TicksTarget нет.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Разбор параметров и выполнения:**

- selfId — Integer serial своего персонажа.
- Числовая форма обновляет отметку, как строковая; параметров у TicksTarget нет.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
