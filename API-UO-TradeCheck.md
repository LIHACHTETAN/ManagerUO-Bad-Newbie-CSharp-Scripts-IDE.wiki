# UO.TradeCheck

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Торговля и продавцы](Runtime-API-35-Trade-and-Vendors)

Возвращает состояние «галочки» (принятия) участника окна безопасной торговли.

## Синтаксис

```text
UO.TradeCheck(windowIndex:Any) -> Integer
UO.TradeCheck(TradeNum:Any, Num:Any) -> Any
UO.TradeCheck(windowIndex:Any, checkbox:Any, stateValue:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `windowIndex` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `TradeNum` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Num` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by Behavior/Notes. |
| `checkbox` | Boolean-like value: TRUE/1 enables the option and FALSE/0 disables it unless Behavior documents another numeric mode. |
| `stateValue` | Boolean-like value: TRUE/1 enables the option and FALSE/0 disables it unless Behavior documents another numeric mode. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.TradeCheck(0)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 0 # windowIndex
VAR arg2 = 2 # checkbox
VAR arg3 = 3 # stateValue
VAR result = UO.TradeCheck(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.TradeCheck(1, 2)
UO.Print(CStr(result))
```

### 4. Условие по полученному числу

```vb
VAR arg1 = 0 # windowIndex
VAR result = UO.TradeCheck(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 5. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 0 # windowIndex
    VAR result = UO.TradeCheck(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.TradeCheck(Arg(0), Arg(1), 0, false));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
