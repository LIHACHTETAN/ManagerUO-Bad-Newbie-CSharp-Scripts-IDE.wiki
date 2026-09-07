# UO.Grab

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Перемещение предметов](Runtime-API-22-Item-Movement)

Подбирает указанный предмет и перемещает его в рюкзак через маршрут Yoko/ClassicUO Grab.

## Синтаксис

```text
UO.Grab() -> Integer
UO.Grab(id:Any) -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `id` | Object/mobile serial or a supported Yoko object reference such as self/backpack/lasttarget/saved object name; hexadecimal and decimal serials are accepted by Variant overloads. |
| `amount` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Count` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `ObjID` | Object/mobile/item serial. Use 0 only when the command explicitly documents 0 as a sentinel. |
| `item` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `container` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `timeout` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.Grab()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 4 аргументов

```vb
VAR arg1 = 1 # amount
VAR arg2 = self # item
VAR arg3 = backpack # container
VAR arg4 = 1000 # timeout
VAR result = UO.Grab(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = UO.Grab(self)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = UO.Grab(1, self)
UO.Print(CStr(result))
```

### 5. Перегрузка: 3 аргументов

```vb
VAR result = UO.Grab(1, self, backpack)
UO.Print(CStr(result))
```

### 6. Условие по полученному числу

```vb
VAR result = UO.Grab()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 7. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = UO.Grab()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_20`
- `InjectionScript.Runtime.InjectionApiUO.Grab`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(CompactGrab(arguments));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
