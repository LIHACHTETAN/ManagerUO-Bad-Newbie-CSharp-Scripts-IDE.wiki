# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.

## Точный синтаксис

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Параметры

- `gumpId` — Необязательный Integer/числовое значение. Резолвер сначала ищет совпавший server/local serial, затем индекс серверного gump. Без аргумента передаётся -1 и выбирается последний gump.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Аргумент с именем gumpId не гарантирует поиск только по ID. CloseGumpUnsafe для серверного gump отправляет кнопку 0, затем удаляет локальное окно. Если gump не найден, действие отсутствует. Это не CancelMenu и не очистка ожидающего WaitGump.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump. В этой стадии вызываются `CloseSimpleGump`. Аргумент с именем gumpId не гарантирует поиск только по ID. CloseGumpUnsafe для серверного gump отправляет кнопку 0, затем удаляет локальное окно. Если gump не найден, действие отсутствует. Это не CancelMenu и не очистка ожидающего WaitGump.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

Метод `CloseSimpleGump` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

Метод `ResolveGumpUnsafe` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

Метод `CloseGumpUnsafe` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseGumpUnsafe`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Закрыть последний gump

```vb
# Закрыть последний gump
#
# Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Форма без аргумента выбирает последний доступный серверный gump.

    # Форма без аргумента выбирает последний доступный серверный gump.
    UO.CancelGump()
END SUB
```

**Разбор параметров и выполнения:**

- Форма без аргумента выбирает последний доступный серверный gump.

### Закрыть gump по известному ID

```vb
# Закрыть gump по известному ID
#
# Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Используется фактический ID первого gump; список может измениться между вызовами.

    # Используется фактический ID первого gump; список может измениться между вызовами.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Используется фактический ID первого gump; список может измениться между вызовами.

### Явный последний индекс

```vb
# Явный последний индекс
#
# Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Значение -1 явно выбирает последний gump в резолвере.

    # Значение -1 явно выбирает последний gump в резолвере.
    UO.CancelGump(-1)
END SUB
```

**Разбор параметров и выполнения:**

- Значение -1 явно выбирает последний gump в резолвере.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
