# UO.LOSOptions

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The Yoko implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

The optional `0x100` flag adds corner validation: on a diagonal ray step both adjacent cardinal cells must remain clear.

## Синтаксис

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

This is a **Yoko / ClassicUO adaptation** of the historical Stealth LOS options, not a byte-for-byte reimplementation of the external Stealth Sphere/RunUO/POL engines. Checks are limited to the **currently loaded ClassicUO map/facet**. If `value` contains an unknown algorithm number in the low byte, the ClassicUO implementation falls back to RunUO-style handling.

`LOSOptions(0)` disables the additional tile-option pass and leaves `CheckLOS` using the portable movement/world-step visibility path.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.LOSOptions()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # value
VAR result = UO.LOSOptions(arg1)
UO.Print(CStr(result))
```

### 3. Явные аргументы и сохранение результата

```vb
VAR result = UO.LOSOptions()
UO.Print(CStr(result))
```

### 4. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = UO.LOSOptions()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
