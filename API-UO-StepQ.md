# UO.StepQ

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

## Синтаксис

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `direction` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `run` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `timeout` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |
| `queue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `waitForAck` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`Direction` — 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW; string aliases only where Behavior lists them.
- `Running` — TRUE/FALSE or 1/0.

## Ограничения

The returned sequence is tied to the real Walker request. Do not assume success until a later ACK or Step result confirms it.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.StepQ(1, 2)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 5 аргументов

```vb
VAR arg1 = 1 # direction
VAR arg2 = 2 # run
VAR arg3 = 1000 # timeout
VAR arg4 = 4 # queue
VAR arg5 = 5 # waitForAck
VAR result = UO.StepQ(arg1, arg2, arg3, arg4, arg5)
UO.Print(CStr(result))
```

### 3. Перегрузка: 3 аргументов

```vb
VAR result = UO.StepQ(1, 2, 1000)
UO.Print(CStr(result))
```

### 4. Перегрузка: 4 аргументов

```vb
VAR result = UO.StepQ(1, 2, 1000, 4)
UO.Print(CStr(result))
```

### 5. Условие по полученному числу

```vb
VAR arg1 = 1 # direction
VAR arg2 = 2 # run
VAR result = UO.StepQ(arg1, arg2)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 6. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 1 # direction
    VAR arg2 = 2 # run
    VAR result = UO.StepQ(arg1, arg2)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_31`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(CompactStepQ(arguments));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
