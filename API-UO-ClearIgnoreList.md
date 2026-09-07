# UO.ClearIgnoreList

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Фильтры поиска](Runtime-API-37-Search-Filters)

Очищает указанный набор игнорирования для поиска.

## Синтаксис

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `list` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`list` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.ClearIgnoreList()
```

### 2. Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # list
UO.ClearIgnoreList(arg1)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    UO.ClearIgnoreList()
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    UO.ClearIgnoreList()
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length == 0)
                    {
                        IgnoreReset();
                        foreach (string key in state.LegacyLists.Keys.Where(value => value.StartsWith(
                                     "Ignore:", StringComparison.OrdinalIgnoreCase)).ToArray())
                            state.LegacyLists.Remove(key);
                    }
                    else
                        state.LegacyLists.Remove("Ignore:" + Text(0));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
