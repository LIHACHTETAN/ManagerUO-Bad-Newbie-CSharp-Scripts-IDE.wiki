# UO.WaitTarget

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

Компактный выбор автоматической цели. Конкретный serial/именованный объект ставится в очередь напрямую. Значения 0 и -1 включают поиск по загруженным персонажам/предметам с фильтрами type, color, distance, notoriety, nearest и maxZ; учитывается Ignore. При отсутствии совпадения подготовленная цель очищается. Команда не начинает каст или применение предмета.

## Синтаксис

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `target` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `type` | Graphic/body filter; `-1` means any. |
| `color` | Hue filter; `-1`/`0xFFFF` means any. |
| `distance` | Maximum distance; omitted uses current `FindDistance`. |
| `notoriety` | Actual Mobile notoriety value or supported mask such as `'5\|6'`. |
| `nearest` | When true, select the nearest matching candidate. |
| `maxZ` | Maximum absolute Z difference from self; omitted uses current `FindVertical`. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
UO.WaitTarget(self)
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = self # target
VAR arg2 = 0x0EED # type
VAR arg3 = -1 # color
VAR arg4 = 5 # distance
VAR arg5 = -1 # notoriety
VAR arg6 = 1 # nearest
VAR arg7 = 7 # maxZ
UO.WaitTarget(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
```

### 3. Перегрузка: 2 аргументов

```vb
UO.WaitTarget(self, 0x0EED)
```

### 4. Перегрузка: 3 аргументов

```vb
UO.WaitTarget(self, 0x0EED, -1)
```

### 5. Перегрузка: 4 аргументов

```vb
UO.WaitTarget(self, 0x0EED, -1, 5)
```

### 6. Перегрузка: 5 аргументов

```vb
UO.WaitTarget(self, 0x0EED, -1, 5, -1)
```

### 7. Перегрузка: 6 аргументов

```vb
UO.WaitTarget(self, 0x0EED, -1, 5, -1, 1)
```

### 8. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = self # target
    UO.WaitTarget(arg1)
END IF
```

### 9. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = self # target
    UO.WaitTarget(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_19`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
