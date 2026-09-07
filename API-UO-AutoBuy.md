# UO.AutoBuy

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Устанавливает автоматический хук для покупки у вендоров.

## Синтаксис

```text
UO.AutoBuy(ItemType:Any, ItemColor:Any, Quantity:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `ItemType` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `ItemColor` | Object/mobile/item serial. Use 0 only when the command explicitly documents 0 as a sentinel. |
| `Quantity` | Quantity/count. 0 may mean all/default only where explicitly supported. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.AutoBuy(1, 2, 3)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # ItemType
VAR arg2 = 2 # ItemColor
VAR arg3 = 3 # Quantity
VAR result = UO.AutoBuy(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # ItemType
    VAR arg2 = 2 # ItemColor
    VAR arg3 = 3 # Quantity
    VAR result = UO.AutoBuy(arg1, arg2, arg3)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
