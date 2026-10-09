# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає чи змінює затримку GrabDelay runtime, що використовується переносами предметів

## Точний синтаксис

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Параметри

- `value` — Необов'язкова затримка у мілісекундах; bridge обмежує до 50..10000.

## Повертає

Без аргументу Integer із поточною GrabDelay. Форма запису повертає Unit, хоча метадані обох форм містять Any.

## Поведінка

- SetDropDelay та GetDropDelay використовують State.GrabDelay. Налаштування задає клієнтську затримку переносів, а не підтвердження їх завершення сервером.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає чи змінює затримку GrabDelay runtime, що використовується переносами предметів У цій стадії викликаються `SetDropDelay`, `GetDropDelay`. SetDropDelay і GetDropDelay використовують State.GrabDelay. Налаштування задає клієнтську затримку переносів, а не підтвердження їх завершення сервером.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

Метод `SetDropDelay` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `GrabDelay`.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetDropDelay`.

#### 3. GetDropDelay

Метод `GetDropDelay` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `GrabDelay`.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetDropDelay`.

Підсумок зовнішньої команди: Без аргументу Integer із поточною GrabDelay. Форма запису повертає Unit, хоча метадані обох форм містять Any.


## Приклади

### Прочитати затримку

```vb
# Прочитати затримку
#
# Читає чи змінює затримку GrabDelay runtime, що використовується переносами предметів
#
# Без аргументу Integer із поточною GrabDelay. Форма запису повертає Unit, хоча метадані обох
# форм містять Any.

SUB Main()
    # Читання повертає мілісекунди.

    # Читання повертає мілісекунди.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Пояснення параметрів і виконання:**

- Читання повертає мілісекунди.

### Встановити затримку

```vb
# Встановити затримку
#
# Читає чи змінює затримку GrabDelay runtime, що використовується переносами предметів
#
# Без аргументу Integer із поточною GrabDelay. Форма запису повертає Unit, хоча метадані обох
# форм містять Any.

SUB Main()
    # Запис встановлює 250 мс.

    # Запис встановлює 250 мс.
    UO.DropDelay(250)
END SUB
```

**Пояснення параметрів і виконання:**

- Запис встановлює 250 мс.

### Кордон знизу

```vb
# Кордон знизу
#
# Читає чи змінює затримку GrabDelay runtime, що використовується переносами предметів
#
# Без аргументу Integer із поточною GrabDelay. Форма запису повертає Unit, хоча метадані обох
# форм містять Any.

SUB Main()
    # Нуль обмежується до 50 мс, після чого відновлюється колишнє значення.

    # Нуль обмежується до 50 мс, після чого відновлюється колишнє значення.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Пояснення параметрів і виконання:**

- Нуль обмежується до 50 мс, після чого відновлюється колишнє значення.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
