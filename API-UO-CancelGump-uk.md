# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.

## Точний синтаксис

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Параметри

- `gumpId` — Необов'язковий Integer/числове значення. Резолвер спочатку шукає збіг server/local serial, потім індекс серверного gump. Без аргументу передається -1 та вибирається останній gump.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Аргумент під назвою gumpId не гарантує пошук тільки по ID. CloseGumpUnsafe для серверного gump відправляє кнопку 0, потім видаляє локальне вікно. Якщо gump не знайдено, дія відсутня. Це не CancelMenu та не очищення чекаючого WaitGump.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump. У цій стадії викликаються `CloseSimpleGump`. Аргумент з ім'ям gumpId не гарантує пошук тільки за ID. CloseGumpUnsafe для серверного gump відправляє кнопку 0, потім видаляє локальне вікно. Якщо gump не знайдено, дія відсутня. Це не CancelMenu та не очищення чекаючого WaitGump.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

Метод `CloseSimpleGump` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

Метод `ResolveGumpUnsafe` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

Метод `CloseGumpUnsafe` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CloseGumpUnsafe`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Закрити останній gump

```vb
# Закрити останній gump
#
# Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Форма без аргументу вибирає останній доступний серверний gump.

    # Форма без аргументу вибирає останній доступний серверний gump.
    UO.CancelGump()
END SUB
```

**Пояснення параметрів і виконання:**

- Форма без аргументу вибирає останній доступний серверний gump.

### Закрити gump за відомим ID

```vb
# Закрити gump за відомим ID
#
# Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Використовується фактичний ID першого gump; список може змінюватися між дзвінками.

    # Використовується фактичний ID першого gump; список може змінюватися між дзвінками.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Використовується фактичний ID першого gump; список може змінюватися між дзвінками.

### Явний останній індекс

```vb
# Явний останній індекс
#
# Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Значення -1 явно вибирає останній gump у резолвері.

    # Значення -1 явно вибирає останній gump у резолвері.
    UO.CancelGump(-1)
END SUB
```

**Пояснення параметрів і виконання:**

- Значення -1 явно вибирає останній gump у резолвері.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
