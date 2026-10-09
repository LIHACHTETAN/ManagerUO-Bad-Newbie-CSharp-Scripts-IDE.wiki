# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надсилає серверний запит статусу вказаного mobile.

## Точний синтаксис

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Параметри

- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- String-форма дозволяє ім'я через GetObject; Форма Integer передає serial прямо. Bridge викликає GameActions.RequestMobileStatus (world, serial, true). Команда не повертає дані та не чекає відповіді. Читайте GetHP/GetMaxHP та інші getters окремо після оновлення світу.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetStatus

Надсилає серверний запит статусу вказаного mobile. String-форма дозволяє ім'я через GetObject; Форма Integer передає serial прямо. Bridge викликає GameActions.RequestMobileStatus (world, serial, true). Команда не повертає дані та не чекає відповіді. Читайте GetHP/GetMaxHP та інші getters окремо після оновлення світу.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetStatus`.

#### 2. GetStatus

Метод `GetStatus` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetStatus`.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetStatus`.

#### 3. GetStatus

Метод `GetStatus` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetStatus`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Запит статусу себе

```vb
# Запит статусу себе
#
# Надсилає серверний запит статусу вказаного mobile.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Надсилається запит статусу, без очікування відповіді.

    # Надсилається запит статусу, без очікування відповіді.
    UO.GetStatus('self')
END SUB
```

**Пояснення параметрів і виконання:**

- Надсилається запит статусу, без очікування відповіді.

### Запит serial

```vb
# Запит serial
#
# Надсилає серверний запит статусу вказаного mobile.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Integer-форма надсилає той самий запит.

    # Integer-форма надсилає той самий запит.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Пояснення параметрів і виконання:**

- Integer-форма надсилає той самий запит.

### Читання після паузи

```vb
# Читання після паузи
#
# Надсилає серверний запит статусу вказаного mobile.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Пауза не гарантує нової відповіді; getters повертають поточну локальну модель.

    # Пауза не гарантує нової відповіді; getters повертають поточну локальну модель.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Пояснення параметрів і виконання:**

- Пауза не гарантує нової відповіді; getters повертають поточну локальну модель.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
