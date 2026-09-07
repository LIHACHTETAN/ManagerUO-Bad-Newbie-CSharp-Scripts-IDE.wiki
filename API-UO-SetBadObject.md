# UO.SetBadObject

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Предметы](Runtime-API-29-Items)

Помечает объекты заданного типа и цвета как непроходимые в указанном радиусе для системы поиска пути.

## Синтаксис

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `ObjType` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `Radius` | Distance/radius in tiles. Explicit distance overrides the shared FindDistance state for overloads that provide it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.SetBadObject(1, -1, 5)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # ObjType
VAR arg2 = -1 # Color
VAR arg3 = 5 # Radius
VAR result = UO.SetBadObject(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # ObjType
    VAR arg2 = -1 # Color
    VAR arg3 = 5 # Radius
    VAR result = UO.SetBadObject(arg1, arg2, arg3)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
state.BadObjects.Add(Arg(0) + "," + Arg(1) + "," + Arg(2)); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
