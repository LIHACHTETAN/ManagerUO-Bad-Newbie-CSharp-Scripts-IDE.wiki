# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає або змінює налаштування прозорості активного профілю.

## Точний синтаксис

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Параметри

- `enabled` — Integer: 0 вимикає, будь-яке ненульове значення включає. Без аргументу налаштування лише читається.

## Повертає

Без аргументу Integer 1/0; Форма з аргументом повертає Unit.

## Поведінка

- Читання за відсутності профілю дає 0. Запис за відсутності профілю друкує помилку; за наявності профілю змінює UseCircleOfTransparency та зберігає профіль. Це візуальне налаштування клієнта.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. CircleTrans

Читає або змінює налаштування прозорості активного профілю. У цій стадії викликаються `CircleTrans`. Читання за відсутності профілю дає 0. Запис за відсутності профілю друкує помилку; за наявності профілю змінює UseCircleOfTransparency та зберігає профіль. Це візуальне налаштування клієнта.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CircleTrans`.

#### 2. CircleTrans

Метод `CircleTrans` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `CircleTrans`.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CircleTrans`.

#### 3. CircleTrans

Метод `CircleTrans` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CircleTrans`.

#### 4. CircleTrans

Метод `CircleTrans` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CircleTrans`.

Результат зовнішньої команди: Без аргументу Integer 1/0; Форма з аргументом повертає Unit.


## Приклади

### Прочитати налаштування

```vb
# Прочитати налаштування
#
# Читає або змінює налаштування прозорості активного профілю.
#
# Без аргументу Integer 1/0; Форма з аргументом повертає Unit.

SUB Main()
    # Читання не змінює профіль.

    # Читання не змінює профіль.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Пояснення параметрів і виконання:**

- Читання не змінює профіль.

### Увімкнути прозорість

```vb
# Увімкнути прозорість
#
# Читає або змінює налаштування прозорості активного профілю.
#
# Без аргументу Integer 1/0; Форма з аргументом повертає Unit.

SUB Main()
    # Запис зберігає увімкнене коло прозорості.

    # Запис зберігає увімкнене коло прозорості.
    UO.CircleTrans(1)
END SUB
```

**Пояснення параметрів і виконання:**

- Запис зберігає увімкнене коло прозорості.

### Відновити колишнє значення

```vb
# Відновити колишнє значення
#
# Читає або змінює налаштування прозорості активного профілю.
#
# Без аргументу Integer 1/0; Форма з аргументом повертає Unit.

SUB Main()
    # Збережений прапор відновлюється після тимчасової зміни налаштування.

    # Збережений прапор відновлюється після тимчасової зміни налаштування.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Пояснення параметрів і виконання:**

- Збережений прапор відновлюється після тимчасової зміни налаштування.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
