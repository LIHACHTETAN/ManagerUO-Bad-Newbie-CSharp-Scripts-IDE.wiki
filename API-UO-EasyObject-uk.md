# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає назву об'єкта без інтерактивного запиту target.

## Точний синтаксис

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Параметри

- `name` — Ім'я запису runtime Objects, що перетворюється на String.
- `object` — Необов'язковий serial/посилання. Без нього зберігається GetLastObject.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- State.Objects.Set замінює запис імені. Одноаргументна форма використовує останній використаний об'єкт, а чи не LastTarget. Наявність об'єкта у світі окремо не перевіряється цією гілкою.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Зберігає ім'я об'єкта без інтерактивного запиту target. У цій стадії викликаються `GetLastObject`. Читається чи змінюється стан `Objects`. State.Objects.Set замінює запис імені. Одноаргументна форма використовує останній використаний об'єкт, а не LastTarget. Наявність об'єкта у світі окремо не перевіряється цією гілкою.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

Метод `GetLastObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastObject`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Зберегти останній об'єкт

```vb
# Зберегти останній об'єкт
#
# Зберігає назву об'єкта без інтерактивного запиту target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Ім'я отримує поточний LastObject.

    # Ім'я отримує поточний LastObject.
    UO.EasyObject('last-used')
END SUB
```

**Пояснення параметрів і виконання:**

- Ім'я отримує поточний LastObject.

### Зберегти себе

```vb
# Зберегти себе
#
# Зберігає назву об'єкта без інтерактивного запиту target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Двохаргументна форма зберігає переданий serial.

    # Двохаргументна форма зберігає переданий serial.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Пояснення параметрів і виконання:**

- Двохаргументна форма зберігає переданий serial.

### Видалити тимчасовий запис

```vb
# Видалити тимчасовий запис
#
# Зберігає назву об'єкта без інтерактивного запиту target.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Forget видаляє лише збережений зв'язок імені.

    # Forget видаляє лише збережений зв'язок імені.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Пояснення параметрів і виконання:**

- Forget видаляє лише збережений зв'язок імені.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
