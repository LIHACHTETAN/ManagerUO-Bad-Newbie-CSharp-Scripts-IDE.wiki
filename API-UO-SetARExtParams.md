# UO.SetARExtParams

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

The values are no longer stored as inert runtime-only strings. Yoko passes them into the actual ClassicUO reconnect selection pipeline:

1. the shard name updates ClassicUO's selected server preference;
2. the character name is supplied through `LastCharacterManager`;
3. the next `UO.Connect()` / reconnect uses those preferences when the server list and character list are received.

The command does **not** enable automatic reconnect by itself. Use the normal AutoReconnect/`SetARStatus` API for that policy.

## Синтаксис

```text
UO.SetARExtParams() -> Any
UO.SetARExtParams(ShardName:Any) -> Any
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Any
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `ShardName` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `CharName` | character name to select after the server character list arrives. Empty or omitted uses the current character name when available. |
| `UseAtEveryConnect` | Boolean/integer flag. `0` makes the requested character override one-shot; non-zero keeps the character selection override for subsequent reconnects. The shard display selection is saved through ClassicUO's normal `LastServerName` settings path. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`ShardName` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `CharName` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `UseAtEveryConnect` — TRUE/FALSE or 1/0.

## Ограничения

`ShardName` is the human-readable server/shard name, not `IP:port` and not the internal profile identity key.
- Selection can only succeed if the requested shard/character is actually returned by the server.
- The connected server's profile folder is created using the actual display server name, for example `Data/Profiles/Age of Power/0x12345678/`.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.SetARExtParams()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 1 # ShardName
VAR arg2 = 2 # CharName
VAR arg3 = 3 # UseAtEveryConnect
VAR result = UO.SetARExtParams(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = UO.SetARExtParams(1)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = UO.SetARExtParams(1, 2)
UO.Print(CStr(result))
```

### 5. Явные аргументы и сохранение результата

```vb
VAR result = UO.SetARExtParams()
UO.Print(CStr(result))
```

### 6. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = UO.SetARExtParams()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;
                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;
                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)
                        ? bridge.ShardName
                        : requestedShard;
                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)
                        ? bridge.GetName(bridge.Self) ?? string.Empty
                        : requestedCharacter;
                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;
                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);
                    return InjectionValue.Unit;
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
