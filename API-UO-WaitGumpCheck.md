# UO.WaitGumpCheck

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

## Синтаксис

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `index` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `state` | Boolean-like runtime value: TRUE/1 enables the option and FALSE/0 disables it unless the command documents another numeric mode. |
| `index2` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `state2` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `index3` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `state3` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.WaitGumpCheck(0, 2)
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 0 # index
VAR arg2 = 2 # state
VAR arg3 = 0 # index2
VAR arg4 = 4 # state2
VAR arg5 = 0 # index3
VAR arg6 = 6 # state3
UO.WaitGumpCheck(arg1, arg2, arg3, arg4, arg5, arg6)
```

### 3. Перегрузка: 4 аргументов

```vb
UO.WaitGumpCheck(0, 2, 0, 4)
```

### 4. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 0 # index
    VAR arg2 = 2 # state
    UO.WaitGumpCheck(arg1, arg2)
END IF
```

### 5. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 0 # index
    VAR arg2 = 2 # state
    UO.WaitGumpCheck(arg1, arg2)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
for (int index = 0; index + 1 < arguments.Length; index += 2)
                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
