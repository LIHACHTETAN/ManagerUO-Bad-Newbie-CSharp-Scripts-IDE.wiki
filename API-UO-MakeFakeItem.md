# UO.MakeFakeItem

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Предметы](Runtime-API-29-Items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, Yoko allocates a free local item serial automatically.

This command does **not** send an item-create request to the Ultima Online server. It is a visual/local runtime object and can disappear when the world is reloaded or the server later sends state that replaces/removes the same serial.

## Синтаксис

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `serial` | optional item serial. `0` asks Yoko to allocate a collision-free local item serial automatically. A non-zero value must be a valid item serial (`0x40000000..0x7FFFFFFF`). |
| `count` | optional stack amount. Values <= 0 are normalized to `1`; values above `65535` are clamped. |
| `color` | optional hue. Clamped to the ClassicUO 16-bit hue domain and normalized by the normal client hue rules. |
| `x` | optional world X coordinate. If omitted, the player's current X is used. |
| `y` | optional world Y coordinate. If omitted, the player's current Y is used. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Requires a loaded player/world.
- This is a client-side visual object; it is not a real server-owned item and cannot be used to create inventory or server resources.
- Supplying a serial already used by an item updates that local item; scripts should normally use `serial=0` unless they intentionally need a stable client-local serial.
- X/Y default to the player's position; Z always uses the player's current Z in this compatibility command.
- The command returns `Unit`; success is observable through world/search APIs rather than a returned serial.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.MakeFakeItem(0x0EED)
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = self # serial
VAR arg3 = 3 # count
VAR arg4 = -1 # color
VAR arg5 = UO.GetX() # x
VAR arg6 = UO.GetY() # y
UO.MakeFakeItem(arg1, arg2, arg3, arg4, arg5, arg6)
```

### 3. Перегрузка: 2 аргументов

```vb
UO.MakeFakeItem(0x0EED, self)
```

### 4. Перегрузка: 3 аргументов

```vb
UO.MakeFakeItem(0x0EED, self, 3)
```

### 5. Перегрузка: 4 аргументов

```vb
UO.MakeFakeItem(0x0EED, self, 3, -1)
```

### 6. Перегрузка: 5 аргументов

```vb
UO.MakeFakeItem(0x0EED, self, 3, -1, UO.GetX())
```

### 7. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 0x0EED # type
    UO.MakeFakeItem(arg1)
END IF
```

### 8. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 0x0EED # type
    UO.MakeFakeItem(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    int graphic = Arg(0);
                    int serial = Arg(1, 0);
                    int amount = Arg(2, 1);
                    int hue = Arg(3, 0);
                    int x = Arg(4, bridge.GetX(bridge.Self));
                    int y = Arg(5, bridge.GetY(bridge.Self));
                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);
                    if (createdSerial == 0)
                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");
                    break;
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
