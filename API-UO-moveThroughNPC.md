# UO.moveThroughNPC

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Настройки движения](Runtime-API-19-Movement-Settings)

The getter returns the stored non-negative Integer; the setter clamps negative input to 0. MoveTo converts the current value to a Boolean with value>0. 0 keeps loaded living mobiles in the collision list; >0 omits their occupancy from scripted A* collision planning.

## Синтаксис

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`value` — Non-negative Integer; 0 = loaded mobiles block A* cells, any value >0 = ignore loaded-mobile occupancy for path planning. Default=1000.

## Пропущенные аргументы

Getter arity 0 returns current state; setter arity 1 changes it. Default runtime value is 1000 (>0, so loaded mobile occupancy is ignored by scripted A* unless changed).

## Ограничения

Ignoring loaded-mobile occupancy can generate a route through a player/NPC that the server later rejects or that becomes occupied while walking. The 4-cell look-ahead and DenyWalk handling replan changed routes, but server rules remain authoritative.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.moveThroughNPC()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # value
VAR result = UO.moveThroughNPC(arg1)
UO.Print(CStr(result))
```

### 3. Явные аргументы и сохранение результата

```vb
VAR result = UO.moveThroughNPC()
UO.Print(CStr(result))
```

### 4. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = UO.moveThroughNPC()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
