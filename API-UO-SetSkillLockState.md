# UO.SetSkillLockState

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Навыки](Runtime-API-18-Skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

## Синтаксис

```text
UO.SetSkillLockState(SkillName:Any, skillState:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `SkillName` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `skillState` | Skill lock enum: 0=Up (gain), 1=Down (loss), 2=Locked. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`SkillName` — Exact/case-insensitive skill name accepted by the runtime skill table, or the numeric/object alternative explicitly shown by the signature.
- `skillState` — Skill lock enum: 0=Up (gain), 1=Down (loss), 2=Locked.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.SetSkillLockState('Hiding', 'Hiding')
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 'Hiding' # SkillName
VAR arg2 = 'Hiding' # skillState
VAR result = UO.SetSkillLockState(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 'Hiding' # SkillName
    VAR arg2 = 'Hiding' # skillState
    VAR result = UO.SetSkillLockState(arg1, arg2)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
