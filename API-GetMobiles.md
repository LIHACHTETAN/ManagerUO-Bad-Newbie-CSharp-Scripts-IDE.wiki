# GetMobiles

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Enumerates loaded World.Mobiles only; ordinary Item objects are excluded. Optional filters and nearest ordering are applied by the shared Search Core.

## Синтаксис

```text
GetMobiles() -> Any
GetMobiles(distance:Any) -> Any
GetMobiles(distance:Any, notoriety:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetMobiles](API-UO-GetMobiles). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `distance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `notoriety` | Actual ClassicUO Mobile.Notoriety value or supported mask/string form; it is not inferred from hue/name/body. |
| `body` | Item/mobile/tile type (graphic/body ID). -1/0xFFFF may mean wildcard only for commands that document it. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `nearest` | Boolean ordering flag. TRUE selects/orders nearest matches first; FALSE preserves the runtime search order. |
| `includeSelf` | Boolean. TRUE allows the player mobile to be included; FALSE excludes self. |
| `aliveOnly` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `visibleOnly` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Only currently loaded mobiles can be returned. Objects outside the loaded ClassicUO world are unavailable to this call.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetMobiles()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 8 аргументов

```vb
VAR arg1 = 5 # distance
VAR arg2 = -1 # notoriety
VAR arg3 = 0x0EED # body
VAR arg4 = 4 # maxZ
VAR arg5 = 1 # nearest
VAR arg6 = 6 # includeSelf
VAR arg7 = 7 # aliveOnly
VAR arg8 = 8 # visibleOnly
VAR result = GetMobiles(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = GetMobiles(5)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = GetMobiles(5, -1)
UO.Print(CStr(result))
```

### 5. Перегрузка: 3 аргументов

```vb
VAR result = GetMobiles(5, -1, 0x0EED)
UO.Print(CStr(result))
```

### 6. Перегрузка: 4 аргументов

```vb
VAR result = GetMobiles(5, -1, 0x0EED, 4)
UO.Print(CStr(result))
```

### 7. Перегрузка: 5 аргументов

```vb
VAR result = GetMobiles(5, -1, 0x0EED, 4, 1)
UO.Print(CStr(result))
```

### 8. Перегрузка: 6 аргументов

```vb
VAR result = GetMobiles(5, -1, 0x0EED, 4, 1, 6)
UO.Print(CStr(result))
```

### 9. Перегрузка: 7 аргументов

```vb
VAR result = GetMobiles(5, -1, 0x0EED, 4, 1, 6, 7)
UO.Print(CStr(result))
```

### 10. Явные аргументы и сохранение результата

```vb
VAR result = GetMobiles()
UO.Print(CStr(result))
```

### 11. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = GetMobiles()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.GetMobiles().Select(serial => new InjectionValue(serial)).ToArray());
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
