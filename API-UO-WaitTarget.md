# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

## Точный синтаксис

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Параметры

- `target` — Положительный разрешённый serial/алиас ставится напрямую, остальные параметры игнорируются. 0 или -1 включает поиск; другой числовой sentinel отменяет следующую цель.
- `type` — Необязательный graphic/type либо маска типов; -1 без ограничения. Именованные типы разрешает ResolveType/ParseTypeMask.
- `color` — Необязательный hue: -1 или 0xFFFF без ограничения.
- `distance` — Необязательный максимум расстояния в клетках; по умолчанию GetFindDistance. Разбор ResolveCompactDistance допускает специальные значения согласно настройке поиска.
- `notoriety` — Необязательный номер/маска notoriety. Непустая маска ограничивает кандидатов Mobile; без неё рассматриваются mobiles и world items.
- `nearest` — Необязательный Boolean, по умолчанию TRUE: сортирует по расстоянию, затем serial.
- `maxZ` — Необязательный максимум abs(Z-selfZ), по умолчанию GetFindVertical.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.
- Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. CompactWaitTarget

Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.

Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetObject`.

Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

    # Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
    UO.WaitTarget("self")
End Sub
```

**Разбор параметров и выполнения:**

- Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.

### Явный вариант

```vb
# Явный вариант
#
# Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры;
    # дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.

    # При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Разбор параметров и выполнения:**

- При поиске исключает self, serial=0, обычный ignore list и выбранные именованные type-фильтры; дубликаты удаляются. Прямой положительный serial эти фильтры не проходит.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и
    # CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам
    # WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

    # Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Разбор параметров и выполнения:**

- Поиск читает только загруженные объекты. Нет совпадений/неверный sentinel — сообщение и CancelNextTarget. Успешный выбор вызывает WaitTargetObject и обновляет TicksTarget. Сам WaitTarget не использует предмет, не открывает target и не ждёт обработки сервера.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
