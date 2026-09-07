# String

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Repeats the supplied character the requested number of times.

## Синтаксис

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `count` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `characterCode` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = String(1, 'example')
UO.Print(CStr(result))
```

### 2. Обработка пустого текста

```vb
VAR arg1 = 1 # count
VAR arg2 = 'example' # value
VAR result = String(arg1, arg2)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 3. Поиск текста в результате

```vb
VAR arg1 = 1 # count
VAR arg2 = 'example' # value
VAR result = String(arg1, arg2)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApi.BasicString`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
