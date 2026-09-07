# UO.Ignore

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Фильтры поиска](Runtime-API-37-Search-Filters)

Добавляет указанный объект в список игнорирования.

## Синтаксис

```text
UO.Ignore(ObjID:Any) -> Any
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `id` | Object/mobile serial or a supported Yoko object reference such as self/backpack/lasttarget/saved object name; hexadecimal and decimal serials are accepted by Variant overloads. |
| `ObjID` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `stateValue` | Boolean-like value: TRUE/1 enables the option and FALSE/0 disables it unless Behavior documents another numeric mode. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.Ignore(self)
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = self # id
VAR arg2 = 2 # stateValue
UO.Ignore(arg1, arg2)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = self # id
    UO.Ignore(arg1)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = self # id
    UO.Ignore(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.Ignore`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
