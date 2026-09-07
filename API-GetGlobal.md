# GetGlobal

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Списки и глобальные значения](Runtime-API-33-Lists-and-Globals)

Возвращает значение глобальной переменной VarName из указанного GlobalRegion .

## Синтаксис

```text
GetGlobal(name:String) -> String
GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetGlobal](API-UO-GetGlobal). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `name` | Named runtime value (String); use the exact registered/saved name expected by GetGlobal. |
| `GlobalRegion` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `VarName` | Named runtime value (String); use the exact registered/saved name expected by GetGlobal. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`GlobalRegion` — Global scope selector: 0/'stealth' for runtime-wide globals, 1/'char' for current-character globals.
- `VarName` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `name` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetGlobal('example')
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 1 # GlobalRegion
VAR arg2 = 2 # VarName
VAR result = GetGlobal(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Обработка пустого текста

```vb
VAR arg1 = 'example' # name
VAR result = GetGlobal(arg1)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 4. Поиск текста в результате

```vb
VAR arg1 = 'example' # name
VAR result = GetGlobal(arg1)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue)
                        ? globalValue : string.Empty);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
