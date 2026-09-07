# UO.Target

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

Разные перегрузки выполняют разные операции. Target() отменяет текущий/подготовленный target. Target(object) ставит объект в очередь, как WaitTargetObject. Target(targetKey,target) отправляет протокольный ответ с явным идентификатором прицела; target может быть serial, именованным объектом или строкой 'lasttile'. Семь аргументов задают targetKey, объект, targetType, graphic/type, x,y,z; targetType=0 — объект, 1 — клетка. Для обычного скрипта предпочтительны WaitTargetObject/WaitTargetTile: targetKey для низкоуровневой формы должен соответствовать серверному запросу.

## Синтаксис

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `object` | Serial или имя загруженного объекта. |
| `targetKey` | Идентификатор серверного запроса target. Это не serial выбранного объекта. |
| `target` | Serial/именованный объект; в двухаргументной форме допустим lasttile. |
| `targetType` | Тип протокольной цели: 0 — объект, 1 — клетка. |
| `type` | Graphic ID, 0–65535. |
| `x` | X игровой клетки. |
| `y` | Y игровой клетки. |
| `z` | Высота -128…127. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Отменить target

```vb
UO.Target()
```

### 2. Поставить свою цель в очередь

```vb
UO.Target(self)
```

### 3. Дать низкоуровневый ответ на текущий прицел

```vb
IF UO.WaitForTarget(3000) THEN
    UO.Target(UO.TargetID(), self)
END IF
```

### 4. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = 1 # targetKey
VAR arg2 = self # target
VAR arg3 = 3 # targetType
VAR arg4 = 0x0EED # type
VAR arg5 = UO.GetX() # x
VAR arg6 = UO.GetY() # y
VAR arg7 = UO.GetZ() # z
UO.Target(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
```

### 5. Перегрузка: 1 аргументов

```vb
UO.Target(self)
```

### 6. Перегрузка: 2 аргументов

```vb
UO.Target(1, self)
```

### 7. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    UO.Target()
END IF
```

### 8. Повторное использование через процедуру

```vb
SUB RunAction()
    UO.Target()
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`
- `InjectionScript.Runtime.InjectionApiUO.Target`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());
                    else CancelTarget();
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
