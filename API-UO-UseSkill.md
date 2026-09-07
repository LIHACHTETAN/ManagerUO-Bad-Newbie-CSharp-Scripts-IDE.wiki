# UO.UseSkill

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Навыки](Runtime-API-18-Skills)

Отправляет запрос на применение заклинания/навыка. Строковая форма с одним аргументом возвращает 1 при принятии запроса клиентом и 0 при неизвестном имени или отказе. Это не подтверждение успешного эффекта на сервере. Форма с target сначала ставит цель в очередь, затем отправляет действие. Компактные формы с target=0/-1 ищут персонажа по фильтрам; явный serial используется напрямую. Последний флаг wait/waitTarget включает ожидание расходования очереди target до 1000 мс; при тайм-ауте возвращается 0 и очередь очищается. Флаг не является длительностью в миллисекундах.

## Синтаксис

```text
UO.UseSkill(SkillName:Any) -> Any
UO.UseSkill(skillName:String) -> Integer
UO.UseSkill(skillName:Any, target:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, waitTarget:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `skillName` | Named runtime value (String); use the exact registered/saved name expected by UseSkill. |
| `SkillName` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `target` | Object/mobile serial or a supported Yoko object reference such as self/backpack/lasttarget/saved object name; hexadecimal and decimal serials are accepted by Variant overloads. |
| `skill` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `distance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `notoriety` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `nearest` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `waitTarget` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
VAR accepted = UO.UseSkill('Hiding')
UO.Print(CStr(accepted))
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = 'Hiding' # skill
VAR arg2 = self # target
VAR arg3 = 5 # distance
VAR arg4 = -1 # notoriety
VAR arg5 = 1 # nearest
VAR arg6 = 6 # maxZ
VAR arg7 = 7 # waitTarget
VAR result = UO.UseSkill(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.UseSkill('Hiding', self)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.UseSkill('Hiding', self, 5)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.UseSkill('Hiding', self, 5, -1)
UO.Print(CStr(result))
```

### 6. Перегрузка: 5 аргументов

```vb
VAR result = UO.UseSkill('Hiding', self, 5, -1, 1)
UO.Print(CStr(result))
```

### 7. Перегрузка: 6 аргументов

```vb
VAR result = UO.UseSkill('Hiding', self, 5, -1, 1, 6)
UO.Print(CStr(result))
```

### 8. Условие по полученному числу

```vb
VAR arg1 = 'Hiding' # skillName
VAR result = UO.UseSkill(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 9. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 'Hiding' # skillName
    VAR result = UO.UseSkill(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_24`
- `InjectionScript.Runtime.InjectionApiUO.UseSkill`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? UseSkill(Text(0)) : bridge.UseSkill(Arg(0)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
