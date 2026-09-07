# UO.SkillVal

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Навыки](Runtime-API-18-Skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

## Синтаксис

```text
UO.SkillVal(skillName:String) -> Integer
UO.SkillVal(skill:Any, variant:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `skillName` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `skill` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `variant` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`skillName` — Exact/case-insensitive skill name accepted by the runtime skill table, or the numeric/object alternative explicitly shown by the signature.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.SkillVal('Hiding')
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 'Hiding' # skill
VAR arg2 = 2 # variant
VAR result = UO.SkillVal(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Условие по полученному числу

```vb
VAR arg1 = 'Hiding' # skillName
VAR result = UO.SkillVal(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 4. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 'Hiding' # skillName
    VAR result = UO.SkillVal(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_12`
- `InjectionScript.Runtime.InjectionApiUO.SkillVal`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
