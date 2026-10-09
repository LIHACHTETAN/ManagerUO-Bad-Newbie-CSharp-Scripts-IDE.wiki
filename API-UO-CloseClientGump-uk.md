# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.

## Точний синтаксис

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Параметри

- `ID` — Integer/числовий ID gump, порівнюваний з ServerSerial. Це не індекс списку та не local serial.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Перебирає ServerGumpsUnsafe, створює знімок всіх збігів та викликає Dispose. Не надсилає кнопку 0 або результат форми серверу. Якщо збігів немає, нічого не змінює.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID. У цій стадії викликаються `CloseClientGump`. Перебирає ServerGumpsUnsafe, створює знімок всіх збігів та викликає Dispose. Не надсилає кнопку 0 або результат форми серверу. Якщо збігів немає, нічого не змінює.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

Метод `CloseClientGump` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CloseClientGump`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Закрити перший gump по ID

```vb
# Закрити перший gump по ID
#
# Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # GetGumpID надає server ID; CloseClientGump видаляє локальні вікна, що збіглися.

    # GetGumpID надає server ID; CloseClientGump видаляє локальні вікна, що збіглися.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetGumpID надає server ID; CloseClientGump видаляє локальні вікна, що збіглися.

### ID із змінної

```vb
# ID із змінної
#
# Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Вкажіть ID потрібного серверного gump; відсутність збігів допустима.

    # Вкажіть ID потрібного серверного gump; відсутність збігів допустима.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Пояснення параметрів і виконання:**

- Вкажіть ID потрібного серверного gump; відсутність збігів допустима.

### Повторне закриття

```vb
# Повторне закриття
#
# Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Після першого Dispose друге закриття зазвичай не знаходить вікно.

    # Після першого Dispose друге закриття зазвичай не знаходить вікно.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Після першого Dispose друге закриття зазвичай не знаходить вікно.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
