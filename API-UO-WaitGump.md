# UO.WaitGump

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

## Синтаксис

```text
UO.WaitGump(Value:Any) -> Any
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `triggerId` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `trigger1` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger2` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger3` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger4` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger5` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger6` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger7` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger8` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger9` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger10` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger11` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger12` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger13` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger14` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger15` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `trigger16` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`Value` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.WaitGump(1)
```

### 2. Расширенная перегрузка: 16 аргументов

```vb
VAR arg1 = 1 # trigger1
VAR arg2 = 2 # trigger2
VAR arg3 = 3 # trigger3
VAR arg4 = 4 # trigger4
VAR arg5 = 5 # trigger5
VAR arg6 = 6 # trigger6
VAR arg7 = 7 # trigger7
VAR arg8 = 8 # trigger8
VAR arg9 = 9 # trigger9
VAR arg10 = 10 # trigger10
VAR arg11 = 11 # trigger11
VAR arg12 = 12 # trigger12
VAR arg13 = 13 # trigger13
VAR arg14 = 14 # trigger14
VAR arg15 = 15 # trigger15
VAR arg16 = 16 # trigger16
UO.WaitGump(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10, arg11, arg12, arg13, arg14, arg15, arg16)
```

### 3. Перегрузка: 2 аргументов

```vb
UO.WaitGump(1, 2)
```

### 4. Перегрузка: 3 аргументов

```vb
UO.WaitGump(1, 2, 3)
```

### 5. Перегрузка: 4 аргументов

```vb
UO.WaitGump(1, 2, 3, 4)
```

### 6. Перегрузка: 5 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5)
```

### 7. Перегрузка: 6 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6)
```

### 8. Перегрузка: 7 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7)
```

### 9. Перегрузка: 8 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8)
```

### 10. Перегрузка: 9 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9)
```

### 11. Перегрузка: 10 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
```

### 12. Перегрузка: 11 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11)
```

### 13. Перегрузка: 12 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12)
```

### 14. Перегрузка: 13 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13)
```

### 15. Перегрузка: 14 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14)
```

### 16. Перегрузка: 15 аргументов

```vb
UO.WaitGump(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15)
```

### 17. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # triggerId
    UO.WaitGump(arg1)
END IF
```

### 18. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # triggerId
    UO.WaitGump(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_27`
- `InjectionScript.Runtime.InjectionApiUO.WaitGump`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
CompactWaitGump(arguments); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
