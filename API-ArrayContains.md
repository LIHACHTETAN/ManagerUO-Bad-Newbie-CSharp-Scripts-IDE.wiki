# ArrayContains

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC](Runtime-API-42-Yoko-BASIC)

Возвращает 1, если первый аргумент является массивом и содержит значение pattern, иначе 0. Результат — число, не массив. Для сравнения элементов используется равенство значений runtime.

## Синтаксис

```text
ArrayContains(array:Any, pattern:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `array` | Массив значений Yoko, созданный через DIM или полученный от команды, возвращающей массив. |
| `pattern` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Проверка числового элемента

```vb
DIM values(3)
values[0] = 1
values[1] = 2
values[2] = 3
VAR present = ArrayContains(values, 2)
UO.Print(CStr(present))
```

### 2. Строки и отсутствие элемента

```vb
DIM words(2)
words[0] = 'north'
words[1] = 'south'
UO.Print(CStr(ArrayContains(words, 'east'))) # 0
```

### 3. Использовать найденное значение в условии

```vb
DIM ids(2)
ids[0] = 1
ids[1] = 2
IF ArrayContains(ids, 2) THEN
    UO.Print('Value is present')
END IF
```

### 4. Условие по полученному числу

```vb
DIM sampleArray(2)
sampleArray[0] = 1
sampleArray[1] = 2
VAR arg1 = sampleArray # array
VAR arg2 = 2 # pattern
VAR result = ArrayContains(arg1, arg2)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 5. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    DIM sampleArray(2)
    sampleArray[0] = 1
    sampleArray[1] = 2
    VAR arg1 = sampleArray # array
    VAR arg2 = 2 # pattern
    VAR result = ArrayContains(arg1, arg2)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApi.ArrayContains`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
