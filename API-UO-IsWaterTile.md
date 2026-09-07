# UO.IsWaterTile

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Тайлы и статика](Runtime-API-34-Tiles-and-Statics)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

## Синтаксис

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.IsWaterTile(UO.GetX(), UO.GetY())
UO.Print(CStr(result))
```

### 2. Условие по полученному числу

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR result = UO.IsWaterTile(arg1, arg2)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 3. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR result = UO.IsWaterTile(arg1, arg2)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.IsWaterTile`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
