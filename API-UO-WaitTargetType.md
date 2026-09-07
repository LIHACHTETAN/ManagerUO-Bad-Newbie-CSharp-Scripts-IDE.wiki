# UO.WaitTargetType

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

Ищет предмет заданной графики в рюкзаке, включая загруженное содержимое вложенных контейнеров, и ставит найденный serial в очередь target. Опущенный color равен -1 (любой цвет). При отсутствии предмета сообщает об этом и отменяет следующий автоматический ответ.

## Синтаксис

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Graphic/body/tile ID. Use a decimal or 0x-prefixed hexadecimal value; wildcard -1/0xFFFF is valid only for overloads whose behavior documents wildcard matching. |
| `color` | Hue/color value. Use decimal or 0x-prefixed hexadecimal; -1 means any/default hue only where the command explicitly supports it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.WaitTargetType(0x0EED)
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
UO.WaitTargetType(arg1, arg2)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 0x0EED # type
    UO.WaitTargetType(arg1)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 0x0EED # type
    UO.WaitTargetType(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
