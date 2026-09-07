# UO.Buy

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

К имени вендора name дописывает ключевое слово покупки из файла injection.ini (обычно это buy) и произносит эту фразу, после чего покупает в меню покупки, которое покажет вендор, вещи согласно списку list.

## Синтаксис

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `quantity` | Quantity/count. 0 may mean all/default only where explicitly supported. |
| `maxPrice` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `name` | Named runtime value (String); use the exact registered/saved name expected by Buy. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.Buy(0x0EED)
```

### 2. Расширенная перегрузка: 5 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = 3 # quantity
VAR arg4 = 4 # maxPrice
VAR arg5 = 'example' # name
UO.Buy(arg1, arg2, arg3, arg4, arg5)
```

### 3. Перегрузка: 2 аргументов

```vb
UO.Buy(0x0EED, -1)
```

### 4. Перегрузка: 3 аргументов

```vb
UO.Buy(0x0EED, -1, 3)
```

### 5. Перегрузка: 4 аргументов

```vb
UO.Buy(0x0EED, -1, 3, 4)
```

### 6. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 0x0EED # type
    UO.Buy(arg1)
END IF
```

### 7. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 0x0EED # type
    UO.Buy(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
