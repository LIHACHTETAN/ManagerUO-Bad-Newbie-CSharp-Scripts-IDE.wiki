# UO.SetGlobal

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Списки и глобальные значения](Runtime-API-33-Lists-and-Globals)

Устанавливает значение глобальной переменной в указанной области видимости.

## Синтаксис

```text
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `name` | Named runtime value (String); use the exact registered/saved name expected by SetGlobal. |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `GlobalRegion` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `VarName` | Named runtime value (String); use the exact registered/saved name expected by SetGlobal. |
| `VarValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.SetGlobal('example', 'example')
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 1 # GlobalRegion
VAR arg2 = 2 # VarName
VAR arg3 = 3 # VarValue
VAR result = UO.SetGlobal(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 'example' # name
    VAR arg2 = 'example' # value
    UO.SetGlobal(arg1, arg2)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 'example' # name
    VAR arg2 = 'example' # value
    UO.SetGlobal(arg1, arg2)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.State.Globals.SetGlobal`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);
                    return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
