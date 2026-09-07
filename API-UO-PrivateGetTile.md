# UO.PrivateGetTile

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Тайлы и статика](Runtime-API-34-Tiles-and-Statics)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

## Синтаксис

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `unknown` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `minTile` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxTile` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 3, 4, 5)
UO.Print(CStr(result))
```

### 2. Обработка пустого текста

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = 3 # unknown
VAR arg4 = 4 # minTile
VAR arg5 = 5 # maxTile
VAR result = UO.PrivateGetTile(arg1, arg2, arg3, arg4, arg5)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 3. Поиск текста в результате

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = 3 # unknown
VAR arg4 = 4 # minTile
VAR arg5 = 5 # maxTile
VAR result = UO.PrivateGetTile(arg1, arg2, arg3, arg4, arg5)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
